# t-minus — Architecture Notes

> Reviewer: MiniMax-M3 (subagent, depth 1)  
> Date: 2026-07-15  
> Scope: `/tmp/superinstance-tminus/t-minus/` (repo slug `t-minus`, crate `t_minus`)  
> Goal: Document for synergy with swarm-anchor (Python multi-agent shared state)

---

## 0. Repository at a glance

```
t-minus/
├── Cargo.toml          (16 deps lines, 1 bin + 1 lib)
├── README.md           (purpose, CLI usage, lifecycle diagram)
├── CONTRIBUTING.md     (contributor norms)
├── LICENSE             (MIT)
├── src/
│   ├── lib.rs          (4 lines — module wiring)
│   ├── types.rs        (218 lines — all core types)
│   ├── db.rs           (115 lines — SQLite layer)
│   ├── engine.rs       (240 lines — Engine + business logic)
│   └── main.rs         (218 lines — clap CLI)
└── tests/
    └── integration.rs  (28 tests, ~280 lines)
```

Total Rust LOC ≈ **795** (very small, single crate). 28 integration tests, **zero unit tests** (see §5).

---

## 1. Purpose & Architecture

### 1.1 What it does

`t-minus` is a **countdown-and-quorum coordinator for multi-agent systems** (`README.md:3`). It models scheduled events where multiple agents must confirm readiness before the event "fires." The aerospace metaphor is explicit: a *T-minus* is the countdown window before an event; in code it is `fire_time = scheduled_at - t_minus` (`src/types.rs:88`). When `now >= fire_time`, a `tick()` checks whether quorum has been reached; if yes the event fires (and is removed), if no, remaining `Pending` attendees are marked `Missed` — unless some attendee is `Deferred`, in which case the event is left in place to give them more time (`src/engine.rs:165-189`).

### 1.2 The core problem

Multi-agent workflows frequently need **gated, quorum-bounded coordination primitives** that survive restarts and are observable on the command line. Examples listed in `README.md:13-18` include rolling deployments (confirm N agents healthy before traffic shift), code reviews (wait for N approvals), and multi-step campaigns where event B depends on event A. t-minus provides those primitives without imposing an execution model — it just tracks state and reports `TickResult { fired, missed }`.

### 1.3 Where it fits in SuperInstance

The BRIEF mentions an ecosystem of sibling repos under `/tmp/superinstance-tminus/` (`BRIEF.md:1-3`). Sibling slugs observed: `lau-tminus`, `terax-fleet-modules`, `tick-engine`, `tminus-music`, `t-minus-rs`. This `t-minus` repo appears to be the **reference/original Rust implementation** (`t-minus-rs` is likely a fork/variant; `tick-engine` is the closest cousin — see §6.4). Its README positions it as part of the SuperInstance umbrella: *"This project is part of the [SuperInstance] ecosystem"* (`CONTRIBUTING.md:3`).

### 1.4 Architecture (one-liner per file)

- `lib.rs` — 4-line facade: re-exports `types::*` and `engine::Engine` (`src/lib.rs:3-4`).
- `types.rs` — pure data: `AgentId`, `EventKind`, `ResponseStatus`, `TMinusEvent`, `Campaign`, `TickResult`, `TMinusError`. **All `Serialize`/`Deserialize`.** No I/O.
- `db.rs` — SQLite CRUD via `rusqlite::Connection`. Schema is two tables (`events`, `campaigns`); complex fields (`attendees`, `dependencies`, `payload`) are serialized to JSON columns (`src/db.rs:8-25`).
- `engine.rs` — the `Engine` struct owns a `Connection` and is the **only** place that mutates state. All public methods follow a load-mutate-save pattern via `db::load_events` / `db::insert_event` (`src/engine.rs:48-51`).
- `main.rs` — clap CLI with two subcommand enums: `Commands` and `CampaignCommands`.

### 1.5 Storage model

A single SQLite file with two tables (`src/db.rs:8-25`):

```sql
events(id PK, kind, scheduled_at RFC3339, t_minus_secs INTEGER,
       organizer, quorum INTEGER, payload JSON, attendees JSON)

campaigns(id PK, name, events JSON, dependencies JSON)
```

Note: **no separate `responses` table** — attendee responses are embedded as a JSON array of `(AgentId, ResponseStatus)` inside `events.attendees`. No indexing beyond PK. No migrations — schema is `CREATE TABLE IF NOT EXISTS` (`src/db.rs:19-25`).

---

## 2. Public API surface

### 2.1 Crate root (`src/lib.rs`)

```rust
pub mod db;
pub mod engine;
pub mod types;
pub use types::*;
pub use engine::Engine;
```
(`src/lib.rs:1-4`) — `db` is **publicly exposed** but only as a module; its items are not re-exported. Consumers should go through `Engine`.

### 2.2 Re-exported types (`src/types.rs`)

| Item | Kind | Signature (abridged) | Purpose |
|---|---|---|---|
| `AgentId` | struct (newtype) | `pub struct AgentId(pub String)` `:9` | Unique agent identifier. |
| `EventKind` | enum | `Meeting \| Checkpoint \| Review \| Deploy \| Custom(String)` `:24` | Categorical event type, parsed from string. |
| `ResponseStatus` | enum | `Pending \| Confirmed \| Deferred(Duration) \| Missed` `:49` | Per-attendee response state. |
| `TMinusEvent` | struct | id, kind, scheduled_at, t_minus, organizer, attendees, quorum, payload `:74` | The central domain object. |
| `Campaign` | struct | id, name, events, dependencies `:108` | Ordered DAG of events. |
| `TickResult` | struct | fired: Vec\<Uuid\>, missed: Vec\<Uuid\> `:139` | Output of `Engine::tick`. |
| `TMinusError` | enum | 7 variants (see below) `:144` | Crate-wide error type, `thiserror`-derived. |

**`TMinusError` variants** (`src/types.rs:144-160`):
`EventNotFound(Uuid)`, `CampaignNotFound(Uuid)`, `NotAttendee(AgentId, Uuid)`, `DependencyCycle(Vec<Uuid>)`, `Database(rusqlite::Error)` (via `#[from]`), `Serde(serde_json::Error)` (via `#[from]`), `InvalidInput(String)`.

### 2.3 `Engine` methods (`src/engine.rs`)

All take `&mut self` except as noted. **All return `Result<_, TMinusError>`** unless flagged.

#### Construction
| Method | Line | Signature | Notes |
|---|---|---|---|
| `new` | `:17` | `fn new(db_path: &Path) -> Result<Self>` | Opens/creates the SQLite file at `db_path`. |
| `in_memory` | `:24` | `fn in_memory() -> Result<Self>` | Uses `:memory:`; primarily for tests. |

#### Events
| Method | Line | Signature | Purpose |
|---|---|---|---|
| `schedule_event` | `:36` | `(kind, scheduled_at: DateTime<Utc>, t_minus: Duration, organizer: AgentId, attendees: Vec<AgentId>, quorum: usize, payload: serde_json::Value) -> Result<TMinusEvent>` | Creates a fresh event with `ResponseStatus::Pending` for every attendee, assigns `Uuid::new_v4()`, persists. |
| `confirm` | `:55` | `(event_id: Uuid, agent_id: &AgentId) -> Result<TMinusEvent>` | Sets that attendee's status to `Confirmed`. Returns updated event clone. |
| `defer` | `:70` | `(event_id: Uuid, agent_id: &AgentId, duration: Duration) -> Result<TMinusEvent>` | Sets status to `Deferred(duration)`. Does **not** itself extend `t_minus` — see `apply_deferral_cascade`. |
| `mark_missed` | `:85` | `(event_id: Uuid) -> Result<TMinusEvent>` | Bulk-flips all `Pending` → `Missed`. |
| `list_events` | `:98` | `(&self) -> Result<Vec<TMinusEvent>>` | Loads all. |
| `get_event` | `:103` | `(id: Uuid) -> Result<Option<TMinusEvent>>` | Single-row lookup. |
| `remove_event` | `:108` | `(id: Uuid) -> Result<bool>` | Hard delete; returns whether anything was deleted. |

#### Campaigns
| Method | Line | Signature | Purpose |
|---|---|---|---|
| `create_campaign` | `:116` | `(name: String) -> Result<Campaign>` | New empty campaign. |
| `campaign_add_event` | `:122` | `(campaign_id, event_id: Uuid) -> Result<Campaign>` | Append event id to campaign.events (no dups). |
| `campaign_link` | `:132` | `(campaign_id, from: Uuid, to: Uuid) -> Result<Campaign>` | Add `(from,to)` edge; **validates no cycle** — reverts on cycle (`:148-153`). |
| `campaign_execution_order` | `:159` | `(&self, campaign_id) -> Result<Vec<Uuid>>` | Topological sort; returns cycle on failure. |
| `list_campaigns` | `:165` | `(&self) -> Result<Vec<Campaign>>` | All campaigns. |
| `get_campaign` | `:170` | `(id: Uuid) -> Result<Option<Campaign>>` | Single-row lookup. |

#### Tick + deferral cascade
| Method | Line | Signature | Purpose |
|---|---|---|---|
| `tick` | `:178` | `(&mut self, now: DateTime<Utc>) -> Result<TickResult>` | Walks all events; for each past `fire_time`: if quorum → fire (and **delete**); else if any `Deferred` attendee → leave; else mark pending as missed. |
| `apply_deferral_cascade` | `:202` | `(event_id: Uuid) -> Result<Option<TMinusEvent>>` | Finds max `Deferred(Duration)` among attendees; if > 0, extends `t_minus` by that amount and resets all `Deferred` → `Pending`. Returns `None` if no defers. |

### 2.4 `TMinusEvent` methods (`src/types.rs:81-120`)

| Method | Line | Purpose |
|---|---|---|
| `fire_time(&self) -> DateTime<Utc>` | `:87` | `scheduled_at - t_minus` |
| `has_quorum(&self) -> bool` | `:92` | `confirmed_count() >= quorum` |
| `confirmed_count(&self) -> usize` | `:97` | counts `Confirmed` |
| `pending_count(&self) -> usize` | `:105` | counts `Pending` |
| `is_fired(&self, now) -> bool` | `:113` | `now >= fire_time && has_quorum()` |
| `is_missed(&self, now) -> bool` | `:118` | `now >= fire_time && !has_quorum()` |
| `time_remaining(&self, now) -> Duration` | `:123` | `fire_time - now` |

### 2.5 `Campaign` methods (`src/types.rs:114-138`)

| Method | Line | Purpose |
|---|---|---|
| `new(name: String) -> Self` | `:115` | Creates empty campaign with fresh Uuid. |
| `execution_order(&self) -> Result<Vec<Uuid>, Vec<Uuid>>` | `:124` | Kahn's-algorithm topological sort. Returns cycle nodes on failure. |

### 2.6 DB functions (`src/db.rs`) — public module surface

| Function | Line | Signature | Purpose |
|---|---|---|---|
| `init_db` | `:8` | `(path: &Path) -> Result<Connection, TMinusError>` | Opens + creates schema. |
| `insert_event` | `:27` | `(conn, event: &TMinusEvent) -> Result<()>` | UPSERT by PK. |
| `load_events` | `:39` | `(conn) -> Result<Vec<TMinusEvent>>` | Full table scan, JSON-deserializes attendees/payload. |
| `delete_event` | `:71` | `(conn, id) -> Result<bool>` | DELETE; returns row count. |
| `insert_campaign` | `:79` | `(conn, campaign: &Campaign) -> Result<()>` | UPSERT. |
| `load_campaigns` | `:88` | `(conn) -> Result<Vec<Campaign>>` | Full table scan. |
| `load_campaign` | `:104` | `(conn, id) -> Result<Option<Campaign>>` | Filters in-memory after `load_campaigns`. |

### 2.7 Traits / protocols

**None.** No `pub trait` is defined in the crate (`rg "^pub trait" src/` → 0 hits). Custom behavior is by enum-variant + match (e.g. `ResponseStatus`).

---

## 3. Key data structures (full definitions)

### 3.1 `AgentId` — `src/types.rs:9-21`

```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct AgentId(pub String);
```
Tuple struct wrapping a `String`. Implements `Display` (`:13`), `From<&str>` (`:17`). Newtype pattern — `Hash + Eq` allows it as a map key. Used everywhere an agent is referenced.

### 3.2 `EventKind` — `src/types.rs:24-46`

```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub enum EventKind {
    Meeting, Checkpoint, Review, Deploy,
    Custom(String),
}
```
Four built-in variants plus an escape hatch. `Display` emits lowercase names; `Custom(s)` renders as `custom:{s}` (`:34-43`). `FromStr` is case-insensitive and falls back to `Custom(other)` for unknown strings (`:38-46`) — note this means parsing **never fails**, only the inferred kind changes.

### 3.3 `ResponseStatus` — `src/types.rs:49-65`

```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub enum ResponseStatus {
    Pending,
    Confirmed,
    Deferred(Duration),
    Missed,
}
```
Per-attendee state. `Deferred` carries the requested delay inline. `Display` formats `deferred:{seconds}s` (`:59`).

### 3.4 `TMinusEvent` — `src/types.rs:74-126`

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TMinusEvent {
    pub id: Uuid,
    pub kind: EventKind,
    pub scheduled_at: DateTime<Utc>,
    pub t_minus: Duration,
    pub organizer: AgentId,
    pub attendees: Vec<(AgentId, ResponseStatus)>,
    pub quorum: usize,
    pub payload: serde_json::Value,
}
```
The core object. Notable design choices:
- `attendees` is a **list of tuples**, not a `HashMap`. This preserves order, which the CLI's `status` output relies on (`src/main.rs:174-181`).
- `payload` is `serde_json::Value` — fully schemaless.
- No `PartialEq`/`Eq` derives — likely because `DateTime`/`Duration`/`serde_json::Value` complicate it; tests use `confirmed_count()` / `has_quorum()` instead.

### 3.5 `Campaign` — `src/types.rs:108-138`

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Campaign {
    pub id: Uuid,
    pub name: String,
    pub events: Vec<Uuid>,
    pub dependencies: Vec<(Uuid, Uuid)>,
}
```
A DAG expressed as parallel lists (events + dependency edges). Topo sort (`execution_order`, `:124`) uses in-degree map + adjacency map built fresh per call (`HashMap<Uuid, usize>`, `HashMap<Uuid, Vec<Uuid>>` — `:128-129`). On cycle, returns the events **not** in the sorted output (`:135-137`).

### 3.6 `TickResult` — `src/types.rs:139-143`

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TickResult { pub fired: Vec<Uuid>, pub missed: Vec<Uuid> }
```
Plain outcome bundle — no summary stats (counts, timing, etc.).

### 3.7 `TMinusError` — `src/types.rs:144-160`

`thiserror`-derived. Two `#[from]` impls collapse `rusqlite` and `serde_json` errors into `Database` / `Serde`. Custom errors are domain-shaped and message-string-formatted.

### 3.8 SQLite row layout (`src/db.rs:10-25`)

Two tables, no indexes besides PK. JSON columns for nested data:

| Table | Columns | Notable |
|---|---|---|
| `events` | id, kind, scheduled_at, t_minus_secs, organizer, quorum, payload, attendees | `attendees` is `serde_json::to_string(&[(AgentId,ResponseStatus);N])` (`:29`); `payload` is `event.payload.to_string()` (`:38`) |
| `campaigns` | id, name, events, dependencies | both arrays JSON-encoded (`:82-83`) |

`t_minus_secs` is `i64` from `Duration::num_seconds()` (`:34`) — **sub-second resolution is silently truncated**.

---

## 4. Integration points

### 4.1 What t-minus consumes (deps)

From `Cargo.toml:13-22`:

| Crate | Version | Features | Role |
|---|---|---|---|
| `uuid` | 1 | `v4, serde` | Event/campaign IDs (`:13`) |
| `chrono` | 0.4 | `serde` | `DateTime<Utc>`, `Duration` (`:14`) |
| `serde` | 1 | `derive` | All type derives (`:15`) |
| `serde_json` | 1 | — | `payload: Value`, JSON column encoding (`:16`) |
| `rusqlite` | 0.31 | `bundled` | SQLite engine + libsqlite3 source (`:17`) |
| `clap` | 4 | `derive` | CLI (`:18`) |
| `thiserror` | 1 | — | Error enum derives (`:19`) |
| `colored` | 2 | — | CLI emoji/colors (`:20`) |
| `tempfile` | 3 (dev) | — | Persistence test fixtures (`:23`) |

**No SuperInstance-internal crate deps.** This is a self-contained, single-binary Rust crate.

### 4.2 What consumes t-minus

Per the README and the BRIEF, t-minus is meant to be embedded into multi-agent systems. README example shows direct library use (`README.md:80-110`). It is **not** published to crates.io by name (no crates.io URL in `Cargo.toml`); installed via `cargo install --git ...` (`README.md:22`).

Sibling repos in `/tmp/superinstance-tminus/` suggest consumers in the SuperInstance ecosystem (`BRIEF.md:1-3`).

### 4.3 CLI surface (`src/main.rs`)

Bin name: `t-minus` (`Cargo.toml:7`). Top-level flag `--db <path>` (default `tminus.db`, `:13`). Subcommands:

```
t-minus schedule <kind> <time> [--quorum N] [--attendees a,b,c] [--payload JSON]
t-minus confirm <event_id> <agent_id>
t-minus defer <event_id> <agent_id> <duration>
t-minus status
t-minus tick
t-minus campaign create <name>
t-minus campaign add <campaign_id> <kind> <time>
t-minus campaign link <campaign_id> <from_event> <to_event>
t-minus campaign order <campaign_id>
t-minus campaign list
```

(`src/main.rs:21-79`) Time parsing supports `+5m`, `+1h`, `+30s`, `+2d`, ISO-8601 (`:85-99, :101-106`). Duration parsing supports `s`/`m`/`h`/`d` suffixes (`:85-100`). Event kind parsing is the lowercase-tolerant `EventKind::FromStr`.

**Notable CLI quirks** (worth flagging in design docs):
- `schedule` hardcodes `t_minus = Duration::zero()` (`src/main.rs:134`), so the `--t-minus` knob doesn't exist on CLI; events fire at `scheduled_at` itself. The library exposes it; CLI does not.
- `schedule` hardcodes organizer as `AgentId("cli")` (`src/main.rs:135`, `:165`).
- `campaign add` hardcodes quorum=1 and payload=Null (`:165-166`).

### 4.4 Wire formats / messages

- **SQLite file** as the on-disk wire format between t-minus invocations.
- **JSON columns** for nested fields — schema-less payload and attendees.
- **No network/IPC/HTTP surface** — there is no client/server mode. The only "wire format" between processes is the shared SQLite file. (A flock of CLI processes reading/writing the same `tminus.db` would race; the API is single-writer.)

### 4.5 Imports per file

- `src/lib.rs` — no imports.
- `src/types.rs:1-4` — `chrono::{DateTime, Duration, Utc}`, `serde::{Deserialize, Serialize}`, `std::fmt`, `uuid::Uuid`.
- `src/db.rs:1-4` — `crate::types::*`, `chrono::{DateTime, Duration, Utc}`, `rusqlite::{params, Connection}`, `std::path::Path`, `uuid::Uuid`.
- `src/engine.rs:1-5` — `crate::db`, `crate::types::*`, `chrono::{DateTime, Duration, Utc}`, `rusqlite::Connection`, `std::path::Path`, `uuid::Uuid`.
- `src/main.rs:1-5` — `clap::{Parser, Subcommand}`, `chrono::{DateTime, Duration, Utc}`, `std::path::PathBuf`, `t_minus::{AgentId, Engine, EventKind}`.

---

## 5. Tests & behaviors

### 5.1 Test inventory — `tests/integration.rs`

**28 integration tests, 0 unit tests** (`grep -c "^#\[test\]"` → 28). All use `Engine::in_memory()` except one persistence test using `tempfile::tempdir` (`:194-210, :300-312`). Helpers `make_engine` (`:6`), `agent` (`:10`), `future_event` (`:14`), `past_event` (`:24`) reduce boilerplate.

### 5.2 Coverage categories

| Category | Tests | Lines |
|---|---|---|
| Event creation & shape | `test_event_creation`, `test_event_kinds`, `test_event_fire_time` | `:39-65` |
| Confirmations | `test_confirm_attendee`, `test_quorum_reached`, `test_confirm_non_attendee_errors`, `test_confirm_nonexistent_event` | `:69-98` |
| Deferrals + cascade | `test_defer_attendee`, `test_deferral_cascade_extends_t_minus` | `:102-118` |
| Tick / lifecycle | `test_tick_fires_quorum_event`, `test_tick_marks_missed`, `test_tick_with_deferred_gives_more_time`, `test_tick_fired_event_removed`, `test_future_event_not_processed_by_tick`, `test_multiple_ticks_idempotent` | `:122-184` |
| Missed detection | `test_mark_missed_pending` | `:188-198` |
| Persistence | `test_events_persist_across_engine_instances`, `test_campaign_persists` | `:202-218, :303-313` |
| Campaign topo sort | `test_campaign_creation`, `test_campaign_add_events`, `test_campaign_topological_sort_linear`, `test_campaign_topological_sort_diamond`, `test_campaign_cycle_detected`, `test_campaign_no_deps_any_order` | `:222-294` |
| Quorum edge cases | `test_quorum_zero_always_met`, `test_quorum_equal_to_attendees` | `:316-334` |
| Parsing/Display | `test_event_kind_from_str`, `test_response_status_display` | `:338-352` |

### 5.3 Notable behaviors surfaced by tests

- **Idempotent tick** (`test_multiple_ticks_idempotent` `:331`): fired events are removed from DB by `tick`, so a second tick finds nothing. Important: fired events are **gone** — no archival, no audit log.
- **Deferred grace period** (`test_tick_with_deferred_gives_more_time` `:144`): tick does **not** mark pending as missed if any attendee is in `Deferred(_)` state. The event stays put; an explicit `apply_deferral_cascade` must be called to extend `t_minus`.
- **Cycle detection is atomic** (`src/engine.rs:148-153` + `test_campaign_cycle_detected` `:281`): adding an edge that would form a cycle is **reverted** — the edge is popped and re-saved before returning the error.
- **Quorum=0 is a free fire** (`test_quorum_zero_always_met` `:317`): `has_quorum()` is `count >= 0`, which is always true. So a 0-quorum event with no confirmations still fires.
- **Cycle error payload is lossy**: `Campaign::execution_order` returns the **events not in the sorted output** (`:135-137`), not the actual edges in the cycle. Useful but imprecise.
- **Persistence is single-file**: events written by one `Engine` instance are visible to a second instance pointed at the same DB (`test_events_persist_across_engine_instances` `:202`).
- **t_minus floors at scheduled_at**: `fire_time = scheduled_at - t_minus` can be **earlier than now-at-schedule-time** if t_minus > remaining time. The CLI uses `t_minus=0` always (`main.rs:134`), so this is library-only behavior.

### 5.4 Edge cases / error modes NOT covered

- **No test for `mark_missed` on a future event** — would it still flip pending → missed? Code at `src/engine.rs:85-97` does not guard on fire_time.
- **No test for double-confirm**: what happens if alice confirms twice? Code at `:55-69` overwrites with `Confirmed` — safe but unverified.
- **No test for `defer` on an already-confirmed agent** — would demote `Confirmed` → `Deferred`, losing the prior status. Worth knowing.
- **No concurrency / multi-process tests** — SQLite + single-writer is the implicit model.
- **No large-payload, malformed-payload, or UTF-8 edge tests** — `serde_json::from_str` failures bubble as `TMinusError::Serde`.

---

## 6. The "synergy with swarm-anchor" verdict

> **swarm-anchor** is described in the BRIEF as a "Python multi-agent shared state" tool. This section asks whether t-minus fills gaps swarm-anchor leaves open, and how it could be wrapped in Python.

### 6.1 What t-minus covers that swarm-anchor likely does NOT

Based on t-minus's surface area:

1. **Quorum-gated event firing** (`has_quorum`, `tick`, `fired`/`missed`) — a primitive explicitly missing from pure state-store designs. swarm-anchor presumably stores state; t-minus computes *when to act on it* given a quorum rule.
2. **Deferral semantics with cascading extensions** (`ResponseStatus::Deferred(Duration)`, `apply_deferral_cascade`) — agents can request more time, and `t_minus` is auto-extended by the max deferral. This is a coordination primitive, not a state one.
3. **DAG-ordered campaigns with cycle detection** (`Campaign::execution_order`) — Kahn's topo sort built in, with write-time cycle prevention in `campaign_link`. Useful for pipeline/release coordination.
4. **Built-in countdown clock per event** (`fire_time`, `time_remaining`, `is_fired`, `is_missed`) — derived from `scheduled_at - t_minus` + `now`.
5. **Single-file SQLite persistence** (`:memory:` for tests, file for ops) — trivial embed; no server needed.

### 6.2 Could t-minus slot directly under swarm-anchor?

**Yes — it should be the time/quorum engine layer.** Concretely:

- swarm-anchor likely owns **agent identity, shared memory slots, pub-sub**. t-minus can own **"when does the swarm act as one"**. Pairing gives: shared state + quorum-bounded actions.
- The `AgentId` type (`types.rs:9`) is the natural join key — agents exist in both worlds.
- The `payload: serde_json::Value` field (`types.rs:81`) can carry a swarm-anchor reference (e.g. `{"anchor_ref": "..."}`) without changes.

### 6.3 Exports most useful to wrap in Python form

If building a `tminus.py` shim over a Python port or a subprocess wrapper, prioritize:

| Priority | Surface | Reason |
|---|---|---|
| **P0** | `Engine.schedule_event`, `Engine.confirm`, `Engine.defer`, `Engine.tick`, `Engine.get_event`, `Engine.list_events` | Core CRUD + lifecycle. |
| **P0** | `TickResult { fired, missed }` | Tick outcome is the integration point. |
| **P1** | `Engine.apply_deferral_cascade` | Non-obvious but essential for the deferral UX. |
| **P1** | `Engine.create_campaign`, `Engine.campaign_add_event`, `Engine.campaign_link`, `Engine.campaign_execution_order` | DAG primitive for pipelines. |
| **P2** | `Engine::in_memory()` equivalent | Per-request isolation in tests. |
| **P2** | `TMinusEvent.{fire_time, has_quorum, confirmed_count, time_remaining, is_fired, is_missed}` | Pure functions — easy to mirror in Python. |
| **P3** | `ResponseStatus` / `EventKind` parsing | Already case-insensitive; trivial to mirror. |

### 6.4 Adjacent repo hints

`/tmp/superinstance-tminus/tick-engine/` is the **closest functional cousin** by name; recommend cross-referencing its docs to detect overlap. `t-minus-rs/` may be a duplicate/fork. `lau-tminus`, `tminus-music`, `terax-fleet-modules` are presumably domain-specific consumers. **Not investigated in this brief** — flagged for parallel subagents.

### 6.5 Open design questions for the Python tool

1. **Re-implement in Python, or FFI/subprocess over the Rust binary?** Re-implementation is small (~795 LOC). FFI keeps the SQLite engine but adds a binding layer.
2. **Replace SQLite with swarm-anchor's store?** Possible but loses the elegant `apply_deferral_cascade` atomicity story. Could keep SQLite as a sidecar.
3. **Cycle prevention UX** — t-minus reverts the edge write on cycle (`engine.rs:148-153`). Python port should preserve this atomicity if concurrency is added.
4. **t_minus sub-second truncation** — `Duration::num_seconds()` (`:34`) loses sub-second precision. Python port should consider ms storage.
5. **Fired events are deleted** (`src/engine.rs:191-193`). For an audit log, either: add an `archive` table in Python, or change Rust to soft-delete. **Design decision needed.**

---

## 7. Citation index (file:line quick ref)

### Types (`src/types.rs`)
- `AgentId`: `:9-21`
- `EventKind`: `:24-46`
- `ResponseStatus`: `:49-65`
- `TMinusEvent`: `:74-126`
- `TMinusEvent::fire_time`: `:87`
- `TMinusEvent::has_quorum`: `:92`
- `TMinusEvent::confirmed_count`: `:97`
- `TMinusEvent::pending_count`: `:105`
- `TMinusEvent::is_fired`: `:113`
- `TMinusEvent::is_missed`: `:118`
- `TMinusEvent::time_remaining`: `:123`
- `Campaign`: `:108-138`
- `Campaign::new`: `:115`
- `Campaign::execution_order`: `:124`
- `TickResult`: `:139-143`
- `TMinusError`: `:144-160`

### DB layer (`src/db.rs`)
- `init_db`: `:8-25`
- `insert_event`: `:27-37`
- `load_events`: `:39-69`
- `delete_event`: `:71-77`
- `insert_campaign`: `:79-87`
- `load_campaigns`: `:88-102`
- `load_campaign`: `:104-108`

### Engine (`src/engine.rs`)
- `Engine::new`: `:17-22`
- `Engine::in_memory`: `:24-28`
- `Engine::schedule_event`: `:36-52`
- `Engine::confirm`: `:55-68`
- `Engine::defer`: `:70-83`
- `Engine::mark_missed`: `:85-96`
- `Engine::list_events`: `:98-100`
- `Engine::get_event`: `:103-106`
- `Engine::remove_event`: `:108-110`
- `Engine::create_campaign`: `:116-120`
- `Engine::campaign_add_event`: `:122-130`
- `Engine::campaign_link` (with cycle revert): `:132-156`
- `Engine::campaign_execution_order`: `:159-163`
- `Engine::list_campaigns`: `:165-167`
- `Engine::get_campaign`: `:170-172`
- `Engine::tick`: `:178-196`
- `Engine::apply_deferral_cascade`: `:202-226`

### CLI (`src/main.rs`)
- `Cli`, `Commands`, `CampaignCommands` enums: `:9-79`
- `parse_duration`: `:85-100`
- `parse_time`: `:101-106`
- `parse_uuid`: `:108-110`
- `main`/`run`: `:112-119` and `:121-218`

### Tests (`tests/integration.rs`)
- Helpers: `:6-32`
- Event creation tests: `:39-65`
- Confirmation tests: `:69-98`
- Deferral tests: `:102-118`
- Tick tests: `:122-184`
- Mark-missed test: `:188-198`
- Persistence tests: `:202-218`, `:303-313`
- Campaign tests: `:222-294`
- Quorum edge cases: `:316-334`
- Parsing/Display tests: `:338-352`
- Idempotent tick test: `:331-340`

---

## Appendix A — Things I could NOT determine from the code

- **Intended deployment topology.** No README section, no comments — single-process CLI is the only model that works without races.
- **Whether `t_minus` is meant to be published to crates.io.** `Cargo.toml` has no `publish` field set; only `repository` URL is given.
- **Whether fired-event deletion is by design or oversight.** No comment at `src/engine.rs:191-193`; behavior is asserted by `test_tick_fired_event_removed` but not justified in prose.
- **Why `t_minus` defaults to `Duration::zero()` in the CLI** (`src/main.rs:134`). Possible explanation: the README's `+5m` syntax already implies the countdown window via `scheduled_at`. Unclear if intentional.
- **Why the cycle error path returns events-not-in-sorted-output** (`src/types.rs:135-137`) instead of the actual cycle edges. The current behavior surfaces "orphan" events; recovering the cycle is harder than it needs to be.
- **Concurrency model.** Code uses `&mut self` exclusively — strictly single-threaded at the API surface. SQLite's `bundled` feature is used; WAL mode is not enabled in `init_db`.