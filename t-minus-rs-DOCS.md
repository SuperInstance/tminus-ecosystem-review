# t-minus-rs — Architecture Notes

> Reviewer: MiniMax-M3 (subagent)
> Date: 2026-07-15
> Scope: `/tmp/superinstance-tminus/t-minus-rs/`
> Goal: Document for synergy with swarm-anchor (Python multi-agent shared state)

---

## 1. Purpose & Architecture

**t-minus-rs** is a zero-dependency Rust crate (~1,312 LOC across four modules in `src/`) that provides four composable time primitives for an AI agent fleet: a 5-field cron expression parser and next-fire-time computer; a hierarchical deadline propagation tree where parent timeouts cascade to children (via status `Expired`/`Cancelled` walk); a dual token-bucket / leaky-bucket rate-limiter pair with optional hard deadlines; and a "band timing" subsystem for clock-less ensemble coordination via per-agent drift, beat/bar/phrase tracking, and a conservation-bounded tempo negotiation algorithm. Per `README.md:6`, the crate's stated thesis is "time as a first-class resource" — cron expressions define *rhythm*, deadline trees define *lifespan*, and rate limiters define *breathing room*. The crate sits in the `temporal` layer of the SuperInstance fleet (per `CAPABILITY.toml:3`), with named integration points to **conservation-law-rs** (energy-aware deadlines), **spectral-fleet-rs** (eigenvalue-weighted scheduling), and **fleet-warden-rs** (system-health-driven rate limiting). It contains **zero external dependencies** beyond the Rust standard library (`Cargo.toml:8-12` has an empty `[dependencies]` table) — making it trivially portable, embeddable, and WASM-friendly. Coverage in this repo also includes fleet ecosystem awareness via `AGENT.md` listing **tminus-dispatcher** (temporal heartbeat keeper), **fleet-bridge** (A2A transport), **symphony-runtime**, **composite-headspace**, and **i2i-bottle-agent** as neighbors.

The crate is organized as a `pub mod` flat namespace (`src/lib.rs:1-4`): `schedule`, `deadline`, `backpressure`, `band_timing`. There is no async runtime dependency — all timers are wall-clock (`Instant::now()`) based and operate through interior mutability with `Mutex` on `Arc`-shared state, so each handle can be cheaply cloned and shared across threads. The design philosophy appears to be "primitive, synchronous, embeddable, lock-based" rather than "tower/middleware-style async"; this makes the crate composable into anything from an in-process CLI helper to a multithreaded orchestrator without forcing the consumer to commit to tokio or another executor.

---

## 2. Public API Surface

### 2.1 Module `schedule` (`src/schedule.rs`)

| Item | Signature | Purpose |
|---|---|---|
| `CronExpr` | `pub struct CronExpr { minute, hour, day_of_month, month, day_of_week : CronField }` | Parsed 5-field cron expression (`src/schedule.rs:7-13`) |
| `CronExpr::parse` | `pub fn parse(expr: &str) -> Result<Self, ParseError>` | Parse a 5-field cron string (`src/schedule.rs:131-141`) |
| `CronExpr::matches` | `pub fn matches(&self, timestamp_secs: u64) -> bool` | Test whether a Unix-seconds timestamp matches (`src/schedule.rs:144-167`) |
| `CronExpr::next_after` | `pub fn next_after(&self, after: u64) -> Option<u64>` | Compute next match ≥ `after`, brute-force scan ≤ ~4 years (`src/schedule.rs:170-178`) |
| `CronField` | `enum CronField { All, Exact(u32), List(Vec<u32>), Range(u32,u32), Step(u32,u32) }` | **Private** — but `pub use schedule::*` re-exports; field validators for `*`, `N`, `A,B,C`, `A-B`, `A/N`, `*/N` (`src/schedule.rs:18-25`) |
| `CronField::matches` | `fn matches(&self, value: u32) -> bool` | Internal predicate for a single field (`src/schedule.rs:27-39`) |
| `CronField::next_match` | `fn next_match(&self, from: u32, max: u32) -> Option<u32>` | **Currently dead code** — prepared for future calendar-queue impl (`src/schedule.rs:43-46`) |
| `ParseError` | `enum ParseError { InvalidFieldCount(usize), InvalidNumber(String), InvalidRange(String), InvalidStep(String), OutOfBounds{field, value, min, max} }` | All parse-time errors with `Display` + `std::error::Error` impls (`src/schedule.rs:51-72`) |
| `now_secs` | `pub fn now_secs() -> u64` | Current unix-epoch seconds, `unwrap_or_default()` on clock skew (`src/schedule.rs:226-231`) |

> **Note (discrepancy):** `INTEGRATION.md:13` mentions a method `next_fire_after(now: SystemTime)` on `CronExpr`, and `INTEGRATION.md:15` calls it `CronExpr::next_after(now)`, and `CAPABILITY.toml:113` advertises `CronExpr::next_fire(now) -> Option<DateTime>`. **None of these exist.** The actual public method is `next_after(&self, after: u64) -> Option<u64>` returning `u64` seconds (`src/schedule.rs:170-178`). Integration docs are aspirational / ahead of the impl.

### 2.2 Module `deadline` (`src/deadline.rs`)

| Item | Signature | Purpose |
|---|---|---|
| `DeadlineStatus` | `pub enum DeadlineStatus { Active, Expired, Cancelled }` | Tri-state lifecycle marker (`src/deadline.rs:5-9`) |
| `DeadlineNode` | `pub struct DeadlineNode { inner: Arc<Mutex<DeadlineInner>> }` | Tree node handle, cheap to clone via `Arc` (`src/deadline.rs:12-14`) |
| `DeadlineNode::new` | `pub fn new(id: u64, deadline: Option<Duration>) -> Self` | Create root node with optional absolute-from-now deadline (`src/deadline.rs:42-52`) |
| `DeadlineNode::id` | `pub fn id(&self) -> u64` | Read node id (`src/deadline.rs:55-57`) |
| `DeadlineNode::status` | `pub fn status(&self) -> DeadlineStatus` | Lazy evaluation: returns `Active` and lazily promotes to `Expired` if `Instant::now() >= deadline` (`src/deadline.rs:60-69`) |
| `DeadlineNode::remaining` | `pub fn remaining(&self) -> Option<Duration>` | Time left or `None` if no deadline / past / non-`Active` (`src/deadline.rs:72-85`) |
| `DeadlineNode::cancel` | `pub fn cancel(&self)` | Set self to `Cancelled` and recursively walk descendants, no-op if not `Active` (`src/deadline.rs:88-96`) |
| `DeadlineNode::check_and_propagate` | `pub fn check_and_propagate(&self) -> DeadlineStatus` | Like `status` but cascades `Expired` to children when transition happens (`src/deadline.rs:99-115`) |
| `DeadlineNode::add_child` | `pub fn add_child(&self, child_id: u64, child_deadline: Option<Duration>) -> DeadlineNode` | Add child, inheriting parent's deadline **tightened** to child's (`src/deadline.rs:118-145`) |
| `DeadlineNode::child_count` | `pub fn child_count(&self) -> usize` | Read number of direct children (`src/deadline.rs:148-150`) |
| `DeadlineNode::deadline_instant` | `pub fn deadline_instant(&self) -> Option<Instant>` | Exposes absolute `Instant` — commented "for testing" (`src/deadline.rs:153-155`) |

> **Inheritance rule** (`src/deadline.rs:120-130`): of `(child, parent)` deadlines, child gets `min(child, parent)`. If child has `None` and parent has `Some`, child gets parent's. If both `None`, child is open-ended. **Child also inherits parent's `status`** (`src/deadline.rs:138`), so a parent created in a `Cancelled` lineage propagates state at creation time.

> **Discrepancy:** README and CAPABILITY reference `tick()` on `DeadlineNode` (`CAPABILITY.toml:114`, README.md:50). **No `tick()` method exists**; the actual API uses lazy `status()` plus explicit `check_and_propagate()`.

### 2.3 Module `backpressure` (`src/backpressure.rs`)

| Item | Signature | Purpose |
|---|---|---|
| `TokenBucket` | `pub struct TokenBucket { state: Arc<Mutex<TokenBucketState>> }` | Burst-capable rate limiter, cloneable handle (`src/backpressure.rs:5-7`) |
| `TokenBucket::new` | `pub fn new(max_tokens: f64, refill_rate: f64, deadline: Option<Duration>) -> Self` | Bucket starts **full**; deadline is wall-clock (`src/backpressure.rs:22-32`) |
| `TokenBucket::try_acquire` | `pub fn try_acquire(&self, count: f64) -> bool` | Refill-then-deduct; returns `false` if past deadline or insufficient tokens (`src/backpressure.rs:35-55`) |
| `TokenBucket::available_tokens` | `pub fn available_tokens(&self) -> f64` | Read current level with refill accrued; clamped to `max_tokens` (`src/backpressure.rs:58-63`) |
| `TokenBucket::is_expired` | `pub fn is_expired(&self) -> bool` | Deadline-expiry check (`src/backpressure.rs:66-72`) |
| `TokenBucket::reset` | `pub fn reset(&self)` | Refill to max immediately (`src/backpressure.rs:75-79`) |
| `LeakyBucket` | `pub struct LeakyBucket { state: Arc<Mutex<LeakyBucketState>> }` | Capacity-bounded queue with continuous drain (`src/backpressure.rs:84-86`) |
| `LeakyBucket::new` | `pub fn new(capacity: f64, drain_rate: f64, deadline: Option<Duration>) -> Self` | Starts empty (`src/backpressure.rs:97-107`) |
| `LeakyBucket::try_send` | `pub fn try_send(&self, amount: f64) -> bool` | Drain-then-add; `false` if overflow or past deadline (`src/backpressure.rs:110-130`) |
| `LeakyBucket::queue_level` | `pub fn queue_level(&self) -> f64` | Current level with drain accrued, floored at 0 (`src/backpressure.rs:133-138`) |
| `LeakyBucket::is_expired` | `pub fn is_expired(&self) -> bool` | Deadline check (`src/backpressure.rs:141-147`) |

> **Discrepancy:** CAPABILITY.toml:113 and INTEGRATION.md:50 reference `LeakyBucket::new(rate, capacity, deadline)` — actual signature is `(capacity, drain_rate, deadline)` (`src/backpressure.rs:97`).

### 2.4 Module `band_timing` (`src/band_timing.rs`)

| Item | Signature | Purpose |
|---|---|---|
| `BandClock` | `pub struct BandClock { pub agent_id: u64, pub base_tempo: f64, pub drift_rate: f64, pub phase_offset: f64, last_tick: f64, pub current_tempo: f64 }` | Per-agent drifting clock; *not* thread-safe (uses `&mut self`) (`src/band_timing.rs:11-21`) |
| `BandClock::new` | `pub fn new(agent_id: u64, base_tempo: f64, drift_rate: f64) -> Self` | Construct a clock at base tempo with the given per-second drift slope (`src/band_timing.rs:24-32`) |
| `BandClock::tick` | `pub fn tick(&mut self, current_time: f64) -> f64` | Advance to `current_time`, return `base_tempo + drift_rate * current_time` (`src/band_timing.rs:35-41`) |
| `BandClock::beat_duration` | `pub fn beat_duration(&self) -> f64` | 60 / current_tempo (`src/band_timing.rs:44-46`) |
| `BandClock::bar_duration` | `pub fn bar_duration(&self) -> f64` | 4 × beat_duration (`src/band_timing.rs:49-51`) |
| `BandClock::phrase_duration` | `pub fn phrase_duration(&self) -> f64` | 4 × bar_duration = 16 × beat_duration (`src/band_timing.rs:54-56`) |
| `BandClock::reset` | `pub fn reset(&mut self)` | Zero phase, reset tempo to base (`src/band_timing.rs:59-63`) |
| `BeatTracker` | `pub struct BeatTracker { pub beat_in_bar: u32, pub bar_in_phrase: u32, pub total_beats: u64, last_beat_time: f64, phase: f64 }` | 4-beat-per-bar / 4-bar-per-phrase counter (`src/band_timing.rs:72-79`) |
| `BeatTracker::new` | `pub fn new() -> Self` | Zero-init tracker (`src/band_timing.rs:82-90`) |
| `BeatTracker::default` | `impl Default` | Forwards to `new()` (`src/band_timing.rs:115-119`) |
| `BeatTracker::update` | `pub fn update(&mut self, dt: f64, beat_duration: f64) -> bool` | Accumulate phase; returns `true` on boundary crossing (`src/band_timing.rs:93-105`) |
| `BeatTracker::phrase_number` | `pub fn phrase_number(&self) -> u64` | `total_beats / 16` (`src/band_timing.rs:108-110`) |
| `BeatTracker::bar_number` | `pub fn bar_number(&self) -> u64` | `total_beats / 4` (`src/band_timing.rs:113-115`) |
| `TempoNegotiator` | `pub struct TempoNegotiator { pub conservation_budget: f64, pub baseline_tempo: f64 }` | Weighted-average tempo convergence w/ conservation clamp (`src/band_timing.rs:127-131`) |
| `TempoNegotiator::new` | `pub fn new(baseline_tempo: f64, conservation_budget: f64) -> Self` | Construct (`src/band_timing.rs:134-140`) |
| `TempoNegotiator::negotiate_tempo` | `pub fn negotiate_tempo(&self, proposals: &[f64], weights: &[f64]) -> f64` | Returns weighted avg clamped to `[baseline − budget, baseline + budget]`; empty input → baseline (`src/band_timing.rs:143-164`) |
| `next_beat` (free fn) | `pub fn next_beat(clock: &BandClock, current_time: f64) -> f64` | Project next beat boundary from a clock (`src/band_timing.rs:170-179`) |

> All four `BandClock` "durations" are `f64` seconds, computed on-demand from `current_tempo`. There is no `Bar`, `Phrase`, or other composite type — counts are returned as integers, durations as floats.

---

## 3. Key Data Structures

### 3.1 `CronExpr` (`src/schedule.rs:7-13`)
```rust
pub struct CronExpr {
    minute: CronField,
    hour: CronField,
    day_of_month: CronField,
    month: CronField,
    day_of_week: CronField,
}
```
Holds the five parsed fields. **No fast-path or precomputed calendar** — every `next_after` call rescans minute-by-minute (`src/schedule.rs:170-178`). The intended extension path is hinted by the dead-code `CronField::next_match` (`src/schedule.rs:43-46`) and the "Ideas for Improvement" #1 in `README.md:91`.

### 3.2 `CronField` (`src/schedule.rs:18-25`)
```rust
enum CronField {
    All,                    // "*"
    Exact(u32),             // "5"
    List(Vec<u32>),         // "1,15,30"
    Range(u32, u32),        // "9-17"
    Step(u32, u32),         // (start, step) — "*/N", "A/N", "M/N"
}
```
**Private** — accessed only through `matches()`. The `(value - start).is_multiple_of(*step)` predicate (`src/schedule.rs:36-37`) requires Rust ≥ 1.87 (uses `u32::is_multiple_of`). Field validation rules at `src/schedule.rs:91-130`:
- `*` → `All` (min)
- `A/N` with `A == *` → `Step(min, N)`; otherwise `Step(A, N)`
- `A-B` → `Range(A, B)`; errors if `lo < min || hi > max || lo > hi` (`src/schedule.rs:107-112`)
- `A,B,C` → `List` with per-value bounds check
- single number → `Exact` with bounds check

### 3.3 `ParseError` (`src/schedule.rs:51-58`)
Five-variant enum, each carries enough context for human-readable messages (`src/schedule.rs:61-71`). Implements `std::error::Error` and `Display`.

### 3.4 `DeadlineNode` / `DeadlineInner` (`src/deadline.rs:12-39`)
```rust
pub struct DeadlineNode { inner: Arc<Mutex<DeadlineInner>> }
struct DeadlineInner {
    id: u64,
    deadline: Option<Instant>,           // absolute wall-clock deadline
    status: DeadlineStatus,
    children: Vec<Arc<Mutex<DeadlineInner>>>,
    parent_id: Option<u64>,
}
```
- Uses `Arc<Mutex<…>>` for both self and each child, so cloning a `DeadlineNode` is reference-counted and threads can hold and pass them freely.
- **Status enum**: `Active | Expired | Cancelled` (`src/deadline.rs:5-9`). Note `status` is lazily mutated on read: `status()` and `check_and_propagate()` may both flip `Active → Expired` if the deadline has passed, but only `check_and_propagate()` walks children.
- **Cascade functions** live at `src/deadline.rs:194-202` (`cascade_cancel`) and `src/deadline.rs:204-212` (`cascade_expire`). Both clone-child-lists-then-drop-the-lock to avoid holding a single mutex across deep recursion, which is correct for arbitrary-depth trees.

### 3.5 `TokenBucketState` (`src/backpressure.rs:9-16`)
```rust
struct TokenBucketState {
    tokens: f64,
    max_tokens: f64,
    refill_rate: f64,        // tokens/sec
    last_refill: Instant,
    deadline: Option<Instant>,
}
```
- **Starts full** (`tokens = max_tokens` at construction, `src/backpressure.rs:25`).
- `try_acquire` always does a refill first using `(now - last_refill).as_secs_f64() * refill_rate` (`src/backpressure.rs:46-48`) — so calls are O(1) and naturally handle variable inter-arrival times.
- Deadline is a **hard gate**: `try_acquire` returns `false` immediately if `now >= deadline` (`src/backpressure.rs:37-40`).

### 3.6 `LeakyBucketState` (`src/backpressure.rs:88-96`)
```rust
struct LeakyBucketState {
    queue_level: f64,
    capacity: f64,
    drain_rate: f64,
    last_drain: Instant,
    deadline: Option<Instant>,
}
```
- **Starts empty** (`queue_level = 0.0`). Mirror image of `TokenBucket`.
- `try_send` drains first, then adds, then admits only if `queue_level + amount <= capacity` (`src/backpressure.rs:120-127`). Same hard-deadline gate semantics.

### 3.7 `BandClock` (`src/band_timing.rs:11-21`)
```rust
pub struct BandClock {
    pub agent_id: u64,
    pub base_tempo: f64,       // BPM at t=0
    pub drift_rate: f64,       // BPM drift per second (can be negative)
    pub phase_offset: f64,     // accumulated drift seconds
    last_tick: f64,
    pub current_tempo: f64,
}
```
- `tick(t)` computes `current_tempo = base_tempo + drift_rate * t` — **a linear drift model**, not a stochastic clock. Real clock-skew intuition rather than physical accuracy.
- **All timing is in seconds as `f64`** — no `Duration` wrapper. Returns beat/bar/phrase durations as floats.

### 3.8 `BeatTracker` (`src/band_timing.rs:72-79`)
```rust
pub struct BeatTracker {
    pub beat_in_bar: u32,      // 0..3
    pub bar_in_phrase: u32,    // 0..3
    pub total_beats: u64,
    last_beat_time: f64,
    phase: f64,                // seconds accrued toward next beat
}
```
Counts in groups of 4 (beat-per-bar, bar-per-phrase). `phrase_number` and `bar_number` are derivable globals; `total_beats` is the canonical monotonic source.

### 3.9 `TempoNegotiator` (`src/band_timing.rs:127-131`)
```rust
pub struct TempoNegotiator {
    pub conservation_budget: f64,    // max ± BPM deviation from baseline
    pub baseline_tempo: f64,
}
```
The "conservation" framing here is **a budget on negotiation variance**, not an energy budget — clamping the average to `[baseline − budget, baseline + budget]`. Empty input → baseline; mismatched proposal/weight length → `panic!` via `assert_eq!` (`src/band_timing.rs:146`).

---

## 4. Integration Points

### 4.1 What this crate **consumes**
Per `Cargo.toml:8-12` there are **zero runtime deps and zero dev-deps**. Pure stdlib Rust. README/CAPABILITY/INTEGRATION mention optional deps (`conservation-law-rs`, `spectral-fleet-rs`, `fleet-warden-rs`) but those are *external* integrations — t-minus-rs itself does not `cargo add` them.

### 4.2 What this crate **provides / exports** (per `CAPABILITY.toml:30-39`)
- `schedule::CronExpr`
- `schedule::CronField`     *(listed in exports but is actually a private `enum` — public re-export via `pub mod` doesn't exist; this entry in CAPABILITY is misleading)*
- `schedule::parse_cron`    *(does not exist — closest: free `fn now_secs()` and `CronExpr::parse`)*
- `deadline::DeadlineNode`
- `deadline::DeadlineStatus`
- `backpressure::TokenBucket`
- `backpressure::LeakyBucket`

> No `lib.rs` `pub use` re-exports — the path `t_minus_rs::schedule::CronExpr` is the canonical import path (per CAPABILITY/INTEGRATION examples, e.g. `INTEGRATION.md:26`, `INTEGRATION.md:43`, `INTEGRATION.md:55`).

### 4.3 CLI / binary surface
**None.** `Cargo.toml:1-6` defines only `[package]`; no `[[bin]]`, no `examples/`, no `src/main.rs`. Pure library crate.

### 4.4 Wire formats / messages
**None.** No serialization, no network code, no serde. All "messaging" is in-process `Arc<Mutex<…>>` shared-state.

### 4.5 Documented integration patterns
| From | To | Pattern | Citation |
|---|---|---|---|
| t-minus | conservation-law-rs | `CronExpr` audits on schedule; `DeadlineNode` tree enforces audit completion | `INTEGRATION.md:30-46`, `CAPABILITY.toml:42-65` |
| t-minus | spectral-fleet-rs | Eigenmode priorities become `DeadlineNode` budgets; `TokenBucket` rate-limits spectral compute | `INTEGRATION.md:48-72`, `CAPABILITY.toml:67-86` |
| t-minus | fleet-warden-rs | `TokenBucket` refill rate reduced when disk pressure high (driven by `fleet-warden` `scanner::full_scan`) | `INTEGRATION.md:74-96`, `CAPABILITY.toml:88-99` |
| t-minus | downstream agents | "Parse cron → compute next fire → create deadline tree → attach rate limiter → execute on schedule" | `INTEGRATION.md:103-105` |

### 4.6 CI
Single `.github/workflows/ci.yml` runs on push/PR to `main, master`: `cargo check`, `cargo test`, `cargo clippy -- -D warnings` (`.github/workflows/ci.yml:13-15`). `-D warnings` enforces zero clippy warnings — a meaningful bar.

---

## 5. Tests & Behaviors

### 5.1 Test inventory
Counted via `#[cfg(test)] mod tests` blocks in each source file:

| Module | Test functions | Citation |
|---|---|---|
| `schedule` | 13 | `src/schedule.rs:236-365` |
| `deadline` | 13 | `src/deadline.rs:216-290` |
| `backpressure` (Token) | 8 (1 unlabeled at end) | `src/backpressure.rs:166-264` |
| `backpressure` (Leaky) | 7 | `src/backpressure.rs:212-264` |
| `band_timing` | 16 (5 BandClock + 5 BeatTracker + 5 TempoNegotiator + 1 next_beat) | `src/band_timing.rs:184-356` |
| **Total** | **~57 unit tests** | — |

### 5.2 Coverage by category
- **Cron parsing**: every variant (`*`, exact, range, list, step with and without start), error paths (field count, out-of-bounds, invalid step/range), `matches()` correctness on real dates (Jan-1-2025 18:00 UTC, etc.), DoW + month filters, `next_after` finding next match and skipping exact-match instant. (`src/schedule.rs:236-365`)
- **Deadline tree**: status transitions, lazy expiry via `status()`, `cancel()` & cascade depth-3, expire-cascade via `check_and_propagate()`, deadline inheritance tightening, child keeps own if tighter, no-deadline parent → no-deadline child, child expiry doesn't affect parent, double-cancel idempotence, child count tracking. (`src/deadline.rs:216-290`)
- **Backpressure**: each bucket has match-within-capacity, reject-over-capacity, refill/drain-over-time, max-cap invariant, deadline-blocks-after-expiry, no-deadline-never-expires, and reset paths. (`src/backpressure.rs:166-264`)
- **Band timing**: clock drift maths, beat/bar/phrase unit conversions, beat boundary at single + multiple cycles, partial-beat no-crossing, phrase wrap, weighted average clamping both ways, empty input handling, weighted-unequal, next_beat projection. (`src/band_timing.rs:184-356`)

### 5.3 Notable behaviors & edge cases
- **`next_after` brute-force** (`src/schedule.rs:170-178`): scans up to `2_200_000` minutes = ~4.17 years. README explicitly notes "trades asymptotic elegance for implementation simplicity" (`README.md:73`). Safe but slow for cron expressions with very rare matches.
- **Cron match clamp at minute boundary** (`src/schedule.rs:172`): `start = (after / 60) * 60` — so asking for "after 12:30:15" begins the scan at 12:30:00. Match still requires `candidate > after`, so the same-minute boundary works correctly.
- **DoW epoch trick** (`src/schedule.rs:156-157`): `(days_since_epoch + 4) % 7` — relies on 1970-01-01 being Thursday. Comment is correct; verified by `day_of_week_filter` test (`src/schedule.rs:340-348`).
- **Lazy deadline transition** (`src/deadline.rs:60-69`, `src/deadline.rs:99-115`): `status()` *may* mutate state, while `remaining()` does not (pure read). This split-sematic is subtle and documented only by test (`expire_propagates_to_children` requires `check_and_propagate()`).
- **Deadline-inheritance tightening** (`src/deadline.rs:120-130`): child of a 60s parent asking for a 120s deadline gets `min(60s, 120s) = 60s`. Verified at `src/deadline.rs:251-258`.
- **Cancellation cascade ignores depth** (`src/deadline.rs:88-96`, `src/deadline.rs:194-202`): recursive via vector clone + iterative descent; lock is held only over the per-node mutation.
- **TokenBucket starts FULL, LeakyBucket starts EMPTY** (`src/backpressure.rs:25` vs `:101`). Consumers must internalize the inversion.
- **Hard deadlines are wall-clock irreversible** (`src/backpressure.rs:37-40`, `src/backpressure.rs:120-122`): after expiry, `try_acquire`/`try_send` return `false` forever — there is no `revive()`.
- **`reset()` on TokenBucket** (`src/backpressure.rs:75-79`) does **not** un-expire a deadline-stuck bucket; the deadline remains checked in `try_acquire`.
- **`available_tokens` includes refill estimate on read** (`src/backpressure.rs:58-63`) without mutating `last_refill`, so multiple readers see consistent refill accounting.
- **`TempoNegotiator::negotiate_tempo`** panics on length mismatch (`src/schedule.rs:146`). Empty input is handled (returns baseline). **Weight sum near zero** (`< 1e-15`) also returns baseline (`src/band_timing.rs:155-158`).
- **`BandClock::tick`** uses *non-mutating* phase accumulation: `phase_offset += drift_rate * dt` (`src/band_timing.rs:39`). A +1 BPM/s drift accumulates 1s of phase per 2 seconds elapsed — small but real; correct for the linear-drift assumption.

### 5.4 Documented pitfalls from INTEGRATION.md:108-114
1. Field order is "minute hour dom month dow", not the Vixie-cron seconds-first order.
2. `status()` is lazy — must be called to observe transition (canonical caveat for distributed use).
3. Token-bucket deadline is a **hard cutoff**, not a soft ramp.
4. Leaky-bucket drain rate is tokens/sec — use small values (≈0.01) for human timescales.

---

## 6. The "Synergy with swarm-anchor" Verdict

**swarm-anchor** (target Python multi-agent shared state) almost certainly provides a coordination substrate — a shared registry, a broadcast/subscribe channel, possibly a blackboard or pub/sub bus. What swarm-anchor likely **lacks** is explicit temporal semantics. Below is what t-minus-rs contributes that swarm-anchor probably doesn't.

### 6.1 What t-minus-rs **adds** over swarm-anchor
1. **Cron expression evaluation** (`src/schedule.rs`) — 5-field `min hour dom month dow` parsing with `*/N`, `A-B`, `A,B,C`. swarm-anchor probably can't answer "when is the next event matching `0 9-17 * * 1-5` (hourly during weekdays)?" in one line.
2. **Hierarchical deadline propagation** (`src/deadline.rs`) — child deadlines tighten to parent on creation; `cancel()`/`check_and_propagate()` cascades to arbitrary depth. This is **structural** state that swarm-anchor's flat key/value/blackboard model probably can't express directly without an external library.
3. **Hard-deadline-aware rate limiting** (`src/backpressure.rs`) — both token-bucket and leaky-bucket with optional irreversible deadline. swarm-anchor can wrap a generic rate-limiter (`asyncio`-throttle, `aiolimiter`) but won't bind the limiter's lifecycle to a deadline.
4. **Drift-tolerant ensemble clocks** (`src/band_timing.rs::BandClock`) — per-agent linear-drift simulation; useful when agents don't share a wall-clock or when you want predictable divergence for testing.
5. **Conservation-bounded tempo negotiation** (`src/band_timing.rs::TempoNegotiator`) — weighted-average convergence clamped to `[baseline − budget, baseline + budget]`. This is *consensus under constraint* — a clean primitive for "let agents vote on tempo, but the fleet can't run away from its baseline."
6. **Beat/bar/phrase tracking** (`src/band_timing.rs::BeatTracker`) — musical-time abstraction; useful when swarm-anchor is choreographing timed multi-agent sequences.

### 6.2 What could slot directly under swarm-anchor
The most useful exports for a Python tool combining swarm-anchor + tminus:

| t-minus-rs export | swarm-anchor use case |
|---|---|
| `CronExpr` + `CronExpr::next_after` | "next sync at" advertised in a shared scheduler slot; agents subscribe to schedule changes |
| `DeadlineNode` | Wrap each in-flight multi-agent task; parent = request deadline, children = sub-task deadlines; `check_and_propagate()` consulted before submitting work |
| `TokenBucket` | Shared rate limit on inter-agent messages (a swarm wide-bus throttle) — store a `TokenBucket` reference in the swarm-anchor registry |
| `LeakyBucket` | Smoothing bursty writes into a durable sink (logs, queues); one bucket per destination |
| `BandClock` + `BeatTracker` | Per-agent heartbeat rhythm registration in swarm-anchor; agents with same `agent_id` share clocks |
| `TempoNegotiator::negotiate_tempo` | "What's our tempo this minute?" — converge proposals into a stored `tempo` value that all agents read |

### 6.3 APIs worth wrapping in Python
A Python tminus-binding would want at minimum:

```python
# Suggested Pythonic surfaces (not in this repo — see verdict §6.4)
class CronExpr: parse(s: str); matches(t: int); next_after(t: int) -> int | None
class DeadlineNode: new(id, deadline=None); add_child(id, deadline=None); status(); remaining(); cancel(); check_and_propagate(); child_count()
class TokenBucket: new(max_tokens, refill_rate, deadline=None); try_acquire(n) -> bool; available_tokens() -> float; is_expired(); reset()
class LeakyBucket: new(capacity, drain_rate, deadline=None); try_send(n) -> bool; queue_level() -> float; is_expired()
class BandClock: new(agent_id, base_tempo, drift_rate); tick(t) -> float; beat_duration() -> float; ...
class BeatTracker: new() / Default; update(dt, beat_dur) -> bool; ...
class TempoNegotiator: new(baseline, budget); negotiate_tempo(proposals, weights) -> float
def now_secs() -> int
```

A `pyo3`/`maturin` binding or a `wasmtime` embed would work given the zero-dep `std`-only design.

### 6.4 Discrepancies with advertised surface
These are real-and-notable when consuming the crate:
1. `CAPABILITY.toml:113` advertises `CronExpr::next_fire(now: SystemTime) -> Option<DateTime>` — **doesn't exist**. Use `next_after(u64) -> Option<u64>` (`src/schedule.rs:170-178`).
2. `CAPABILITY.toml:114` advertises `DeadlineNode::tick()` — **doesn't exist**. Use `status()` or `check_and_propagate()` (`src/deadline.rs:60-115`).
3. `CAPABILITY.toml:24` (export list) names `schedule::CronField` and `schedule::parse_cron` — `CronField` is a private enum (`src/schedule.rs:18-25`); `parse_cron` doesn't exist. Use `CronExpr::parse`.
4. `CAPABILITY.toml:113` and `INTEGRATION.md:50` advertise `LeakyBucket::new(rate, capacity, deadline)` — actual signature is `(capacity, drain_rate, deadline)` (`src/backpressure.rs:97`). **Arg order is inverted in the docs.**
5. `INTEGRATION.md:103` references `CronExpr::next_fire_after(now: SystemTime)` — doesn't exist.

These discrepancies suggest the CAPABILITY/INTEGRATION docs were written ahead of (or aspirationally beyond) the actual impl. A Python wrapper MUST use the real signatures, not the docs.

### 6.5 Verdict
**Strong synergy.** t-minus-rs complements swarm-anchor by giving the shared-state layer first-class time primitives (cron, deadline cascade, deadline-aware rate limiting, ensemble tempo). The zero-dep `std`-only design makes it trivially portable to any Python<->Rust binding strategy (PyO3, subprocess + JSON, WASM). The cleanest integration is to expose **CronExpr**, **DeadlineNode**, **TokenBucket**, **LeakyBucket**, and **TempoNegotiator** as Python classes wrapping the `Arc<Mutex<…>>` handles, keeping internal clocks and mutexes thread-safe and shared across process boundaries by passing handles over the swarm-anchor wire. **Highest-leverage single primitive:** `DeadlineNode` (cascade + inheritance + laziness is unique among the listed tminus neighbors). **Lowest-leverage:** `BeatTracker` (musical framing is real but adjacent to typical agent-fleet concerns).

---

## 7. Citation Index (file:line)

- `README.md:6` — crate thesis ("time as first-class resource")
- `README.md:11-13` — module table (`schedule`, `deadline`, `backpressure`)
- `README.md:18-20` — Quick Start example
- `README.md:50`, `README.md:54` — `DeadlineNode::tick` (does not exist; docs drift)
- `README.md:73` — `O(years × minutes)` complexity note
- `README.md:91` — "Ideas for Improvement" #1 (calendar-queue next_after)
- `README.md:103-113` — ecosystem neighbors (fleet-warden, conservation-law, categorical-agents, spectral-fleet)
- `Cargo.toml:1-6` — package metadata
- `Cargo.toml:8-12` — empty `[dependencies]`, `[dev-dependencies]`
- `CAPABILITY.toml:2-3` — `layer = "temporal"`
- `CAPABILITY.toml:6-23` — `provides.capabilities` (6 capabilities; `cron_expression`, `deadline_node`, `token_bucket` structs)
- `CAPABILITY.toml:30-39` — `exports` (note: `parse_cron`, `CronField` do not exist; `LeakyBucket` arg order is wrong)
- `CAPABILITY.toml:42-99` — `integrates.*` (conservation_rhythm, spectral_fleet, fleet_warden)
- `CAPABILITY.toml:101-114` — `onboarding` examples + advertised API surface (with drift)
- `INTEGRATION.md:1-14` — overview (mentions `next_fire_after` which doesn't exist)
- `INTEGRATION.md:26-28` — integration example imports
- `INTEGRATION.md:30-46` — conservation_rhythm integration
- `INTEGRATION.md:48-72` — spectral-fleet integration
- `INTEGRATION.md:74-96` — fleet-warden integration (note LeakyBucket arg order)
- `INTEGRATION.md:103-105` — agent integration pattern
- `INTEGRATION.md:108-114` — common pitfalls
- `AGENT.md:1-13` — "Ensign Rs" persona, fleet neighbors list
- `memory/JOURNAL.md:1-12` — initialization entry 2026-06-08
- `.github/workflows/ci.yml:13-15` — `cargo check`, `cargo test`, `cargo clippy -D warnings`
- `src/lib.rs:1-4` — module declarations
- `src/schedule.rs:7-13` — `CronExpr` struct
- `src/schedule.rs:18-25` — `CronField` enum (private)
- `src/schedule.rs:27-39` — `CronField::matches`
- `src/schedule.rs:43-46` — `CronField::next_match` (dead code)
- `src/schedule.rs:51-71` — `ParseError` + `Display`
- `src/schedule.rs:73` — `impl std::error::Error for ParseError {}`
- `src/schedule.rs:77-130` — `parse_field` (all variants: `*`, step, range, list, exact)
- `src/schedule.rs:131-141` — `CronExpr::parse`
- `src/schedule.rs:144-167` — `CronExpr::matches` (UTC; epoch DoW trick at 156-157)
- `src/schedule.rs:170-178` — `CronExpr::next_after` (brute-force 2.2M minutes)
- `src/schedule.rs:182-209` — `days_to_date`
- `src/schedule.rs:211-213` — `is_leap`
- `src/schedule.rs:226-231` — `now_secs`
- `src/schedule.rs:236-365` — test module (13 tests)
- `src/deadline.rs:5-9` — `DeadlineStatus`
- `src/deadline.rs:12-14` — `DeadlineNode`
- `src/deadline.rs:16-24` — `DeadlineInner`
- `src/deadline.rs:42-52` — `DeadlineNode::new`
- `src/deadline.rs:55-57` — `id`
- `src/deadline.rs:60-69` — `status` (lazy expiry)
- `src/deadline.rs:72-85` — `remaining`
- `src/deadline.rs:88-96` — `cancel` (cascade)
- `src/deadline.rs:99-115` — `check_and_propagate`
- `src/deadline.rs:118-145` — `add_child` (inheritance + tightening)
- `src/deadline.rs:148-150` — `child_count`
- `src/deadline.rs:153-155` — `deadline_instant` (testing escape hatch)
- `src/deadline.rs:194-202` — `cascade_cancel`
- `src/deadline.rs:204-212` — `cascade_expire`
- `src/deadline.rs:216-290` — test module (13 tests)
- `src/backpressure.rs:5-7` — `TokenBucket`
- `src/backpressure.rs:9-16` — `TokenBucketState`
- `src/backpressure.rs:22-32` — `TokenBucket::new` (starts full)
- `src/backpressure.rs:35-55` — `try_acquire` (refill-then-deduct + deadline gate)
- `src/backpressure.rs:58-63` — `available_tokens`
- `src/backpressure.rs:66-72` — `is_expired`
- `src/backpressure.rs:75-79` — `reset`
- `src/backpressure.rs:84-86` — `LeakyBucket`
- `src/backpressure.rs:88-96` — `LeakyBucketState`
- `src/backpressure.rs:97-107` — `LeakyBucket::new` (starts empty)
- `src/backpressure.rs:110-130` — `try_send` (drain-then-add)
- `src/backpressure.rs:133-138` — `queue_level`
- `src/backpressure.rs:141-147` — `LeakyBucket::is_expired`
- `src/backpressure.rs:166-264` — test module (15 tests)
- `src/band_timing.rs:1-6` — module docstring
- `src/band_timing.rs:11-21` — `BandClock` struct
- `src/band_timing.rs:24-32` — `BandClock::new`
- `src/band_timing.rs:35-41` — `BandClock::tick`
- `src/band_timing.rs:44-46` — `beat_duration`
- `src/band_timing.rs:49-51` — `bar_duration`
- `src/band_timing.rs:54-56` — `phrase_duration`
- `src/band_timing.rs:59-63` — `BandClock::reset`
- `src/band_timing.rs:72-79` — `BeatTracker` struct
- `src/band_timing.rs:82-90` — `BeatTracker::new`
- `src/band_timing.rs:93-105` — `BeatTracker::update`
- `src/band_timing.rs:108-110` — `phrase_number`
- `src/band_timing.rs:113-115` — `bar_number`
- `src/band_timing.rs:115-119` — `Default` for `BeatTracker`
- `src/band_timing.rs:127-131` — `TempoNegotiator` struct
- `src/band_timing.rs:134-140` — `TempoNegotiator::new`
- `src/band_timing.rs:143-164` — `negotiate_tempo` (weighted avg + clamp)
- `src/band_timing.rs:170-179` — `next_beat` free function
- `src/band_timing.rs:184-356` — test module (16 tests)

*End of architecture notes. Heavy detail, file:line citation throughout.*
