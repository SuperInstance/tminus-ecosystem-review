# tick-engine — Architecture Notes

> Reviewer: MiniMax-M3 (subagent, depth 1)
> Date: 2026-07-15 (initial), 2026-07-16 (post-audit refresh)
> Scope: `/tmp/superinstance-tminus/tick-engine/` (crate `tick_engine`)
> Goal: Document for synergy with swarm-anchor (Python multi-agent shared state)

---

## 0. Repository at a glance

```
tick-engine/
├── Cargo.toml          (no deps; pure stdlib)
├── README.md           (purpose: BPM clock, swing, T-minus events)
├── AGENT.md            (architectural intent)
├── LICENSE             (MIT)
└── src/
    └── lib.rs          (274 lines — single-file, 4 types)
```

Total Rust LOC ≈ **274** (very small, single-file). **17 unit tests** at the bottom of `lib.rs`. Zero dependencies — no `serde`, no `uuid`, no `time` crate.

---

## 1. Purpose & Architecture

### 1.1 What it does

`tick-engine` is the **clock primitive** for tminus. It provides:

- `Tick` — a single tick record: `{ id, timestamp, delta }`.
- `TickSchedule` — a repeating tick schedule driven by BPM with optional swing. `next_tick()` returns the next tick in monotonically-increasing order.
- `Tempo` — BPM value with energy-based adaptation. `adapt(energy)` scales BPM by `(1 + (energy - 0.5) * 0.4)`, clamped to `[30, 300]`.
- `TMinusEvent` — a countdown event scheduled N ticks in the future, with a priority. `tick()` decrements; `is_ready()` is true when `ticks_until == 0`.

The repo is **single-file, 274 lines** (`src/lib.rs`). No persistence, no async, no I/O. Pure data + arithmetic.

### 1.2 The core problem

Most clocks in distributed systems advance at fixed intervals (heartbeats every N seconds). `tick-engine` makes the clock **adaptive**:

- **BPM**: beats per minute as the cadence unit. 60 BPM = 1 second/beat; 120 BPM = 0.5s/beat; 300 BPM = 0.2s/beat.
- **Swing**: off-beat ticks get a small extra delay, mimicking musical swing. `swing=0` → straight 8ths; `swing=1` → heavily swung (interval * 1 * 0.33 added to off-beats).
- **Energy**: a signal in [0, 1] that adapts BPM. High energy = faster; low = slower.

This lets a swarm agent's heartbeat cadence respond to workload — slower when idle (low energy), faster when busy (high energy).

### 1.3 Where it fits in SuperInstance

`tick-engine` is the **clock** layer. Sister repos:

- `t-minus` — countdown + quorum (the *coordinator*)
- `t-minus-rs` — cron, deadlines, rate limiters (the *engine*)
- `tminus-music` — predict-and-confirm (the *predictor*)
- `lau-tminus` — typed event matching + precompiled scripts (the *perceiver*)
- `terax-fleet-modules` — model router + context fetcher (the *router*)

`tick-engine` is the smallest and most focused — it provides just the clock. It underpins `t-minus-rs`'s `TempoMap`/`EnsembleTempo` for multi-agent tempo negotiation.

### 1.4 Architecture (4 types, ~80 LOC of logic)

| Type | Purpose |
|------|---------|
| `Tick` | Single tick record: `{ id, timestamp, delta }` |
| `TickSchedule` | Repeating BPM clock with swing |
| `Tempo` | BPM value with adaptive `adapt(energy)` |
| `TMinusEvent` | Countdown event with priority |

The rest of the file (~190 lines) is tests.

---

## 2. Public API

### 2.1 Core types

```rust
pub struct Tick {
    pub id: u64,
    pub timestamp: f64,
    pub delta: f64,
}

pub struct TickSchedule {
    pub bpm: f64,
    pub swing: f64,
    pub next_tick: u64,
}

pub struct Tempo {
    pub bpm: f64,
    pub min_bpm: f64,    // default 30.0
    pub max_bpm: f64,    // default 300.0
}

pub struct TMinusEvent {
    pub ticks_until: u64,
    pub action: String,
    pub priority: f64,
}
```

### 2.2 TickSchedule — the BPM clock

```rust
impl TickSchedule {
    pub fn new(bpm: f64, swing: f64) -> Self;  // swing clamped to [0, 1]
    pub fn tick_interval(&self) -> f64;         // 60.0 / bpm
    pub fn swing_offset(&self, tick_id: u64) -> f64;
    pub fn next_tick(&mut self) -> Tick;
}
```

`swing_offset` returns:

- 0.0 if `tick_id` is even (on-beat)
- `interval * swing * 0.33` if `tick_id` is odd (off-beat)

`next_tick()` returns the next tick and increments `next_tick`:

```rust
let id = self.next_tick;
let interval = self.tick_interval();
let swing = self.swing_offset(id);
let delta = interval + swing;
let timestamp = id as f64 * interval + swing;  // cumulative position
self.next_tick += 1;
```

Note: `timestamp` is **cumulative position** (in seconds from start), not wall-clock. The Python port preserves this.

### 2.3 Tempo — energy-adaptive BPM

```rust
impl Tempo {
    pub fn new(bpm: f64) -> Self;
    pub fn adapt(&mut self, energy: f64);  // energy in [0, 1]
    pub fn clamp(&mut self);
}
```

`adapt` formula:

```rust
let energy = energy.clamp(0.0, 1.0);
let factor = 1.0 + (energy - 0.5) * 0.4;
self.bpm *= factor;
self.clamp();
```

Energy = 0.0 → factor = 0.8 → bpm *= 0.8 (20% slower)
Energy = 0.5 → factor = 1.0 → bpm unchanged (neutral)
Energy = 1.0 → factor = 1.2 → bpm *= 1.2 (20% faster)

Clamped to `[30, 300]`. The 0.4 multiplier and 20% max adjustment are hard-coded.

### 2.4 TMinusEvent — countdown

```rust
impl TMinusEvent {
    pub fn new(ticks_until: u64, action: String, priority: f64) -> Self;
    pub fn tick(&mut self);                  // decrement if > 0
    pub fn is_ready(&self) -> bool;          // true if ticks_until == 0
    pub fn compare_priority(&self, other: &Self) -> Ordering;
}
```

The countdown is tick-based, not time-based. The caller is responsible for ticking every schedule beat. There's no scheduler; this is just the data + arithmetic.

---

## 3. Strengths, weaknesses, design choices

### Strengths

- **Tiny**: 274 lines, 4 types. Maximum signal-to-noise.
- **No deps**: pure stdlib Rust. Trivial to port.
- **Clear contract**: each type does one thing. `TickSchedule` doesn't know about tempo adaptation; `Tempo` doesn't know about swing.
- **Musical framing**: BPM, swing, off-beat — intuitive if you know music theory.

### Weaknesses

- **No scheduler**: the caller must wire `TickSchedule::next_tick()` into their own loop. Easy to misuse.
- **No persistence**: state lives in memory. Restart loses everything.
- **No ensemble tempo**: the `TempoMap`/`EnsembleTempo` mentioned in `t-minus-rs-DOCS.md` is NOT here. That coordination primitive lives elsewhere.
- **Hard-coded 0.4 factor in `adapt`**: should be configurable.
- **`TMinusEvent` has no queue management**: no way to schedule multiple events and dispatch them in order.
- **`timestamp` is cumulative position**, not wall-clock. Confusing for callers who expect `Instant::now()` semantics.

### Design choices

- **`pub` fields everywhere**: callers can read/write state directly. Trust the consumer.
- **`tick_id % 2 == 1` for swing**: even/odd tick distinction. Simple but not extensible (no support for triplet swing, etc.).
- **0.33 swing coefficient**: a musical convention from jazz drumming (swing eighths = 2:1 ratio of long-short, equivalent to ~33% delay on off-beats).

---

## 4. Synergy with swarm-anchor / swarm-tminus

### 4.1 What ported cleanly to `swarm_tminus.tempo`

| Rust type | Python port | Notes |
|-----------|-------------|-------|
| `Tick` | `Tick(NamedTuple)` | same fields; uses NamedTuple for immutability |
| `TickSchedule` | `TickClock` | renamed for clarity; added `min_bpm`/`max_bpm` |
| `Tempo` | (inlined into TickClock) | Python port doesn't separate Tempo from schedule |
| `TMinusEvent` | `CountdownEvent` | different design (Python version is quorum-based) |
| `tick_interval()` | `tick_interval()` | identical |
| `swing_offset(id)` | `swing_offset(interval, swing, tick_id)` | takes interval as param |
| `next_tick()` | `next_tick(now_unix=None)` | added optional wall-clock param |
| `adapt(energy)` | `adapt(energy)` | identical logic |
| `clamp()` | (implicit in adapt) | Python clamp happens inside adapt |

### 4.2 What DIDN'T port

- **`TMinusEvent`**: replaced by the more elaborate `CountdownEvent` from `t-minus`. The tick-engine version has just `ticks_until`/`action`/`priority`; the t-minus version has quorum + subscribers + status.
- **Musical frame**: `TickClock` keeps the BPM vocabulary but the `time_signature` field is unused (same as in `tminus-music.TMinusPredictor.key`).
- **No scheduler integration**: still caller-driven.

### 4.3 Test count

`tests/test_tempo.py` has 34 tests. The Rust repo has 17 unit tests. Python port has 2× the tests because:

1. **More edge cases**: min/max BPM clamping, energy=0/1 boundaries.
2. **`TempoNegotiator`**: added in the Python port (multi-agent tempo agreement) — not in upstream. 6 tests for that alone.
3. **More boundary tests**: zero BPM, negative BPM, etc.

### 4.4 `TempoNegotiator` — Python-port addition

The Rust repo has no ensemble tempo primitive. `swarm_tminus.tempo.TempoNegotiator` was added in v0.1.0:

```python
class TempoNegotiator:
    """Multi-agent tempo negotiation.

    Each agent proposes a BPM. `negotiated()` returns the BPM nearest
    the median proposal (within tolerance), or None if no proposal is
    within tolerance of any other.
    """
```

This is a v0.1.0 addition documented as "from t-minus-rs::band_timing" — but `band_timing` isn't in this Rust repo. It may live in `t-minus-rs` or be aspirational. Not a bug, just a sourcing question.

---

## 5. Bug audit (carried forward)

From the swarm-tminus v0.2.0 audit (see `swarm-tminus/AUDIT_v0.2.0.md`):

- **`tempo.py`** has no major bugs. All tests pass (34).
- **Minor**: `TempoNegotiator.negotiated` docstring says "nearest the median" but implementation picks "median of compatible candidates". Semantically reasonable, docstring under-describes.

The tick-engine Rust source has **no known bugs** — the audit covers the Python port, not the upstream.

---

## 6. Cross-references

| Concept | Synergizes with | How |
|---------|-----------------|-----|
| `TickSchedule.next_tick()` | `swarm-anchor.Heartbeat` cadence | Drives heartbeat timing |
| `Tempo.adapt(energy)` | `Othismos` pressure signal | Energy IS constraint pressure on the edge |
| BPM / swing | `flux-spec-monitor` scheduling | Both work in human time + tempo |
| `TMinusEvent.priority` | `swarm-tminus.CountdownEvent.quorum_required` | Different ways to rank urgency |
| `min_bpm`/`max_bpm` clamp | `ShepherdsConsole` "BPM safe range" indicator | Both expose tempo bounds |

---

## 7. Reading order

1. `src/lib.rs:1-30` — `Tick` + `TickSchedule`
2. `src/lib.rs:60-90` — `Tempo`
3. `src/lib.rs:90-120` — `TMinusEvent`
4. `src/lib.rs:120-274` — 17 tests
5. Compare against `swarm_tminus.tempo` in `swarm-tminus/swarm_tminus/tempo.py`

---

*End of notes.*