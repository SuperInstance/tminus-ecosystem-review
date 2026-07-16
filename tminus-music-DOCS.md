# tminus-music — Architecture Notes

> Reviewer: MiniMax-M3 (subagent, depth 1)
> Date: 2026-07-15 (initial), 2026-07-16 (post-audit refresh)
> Scope: `/tmp/superinstance-tminus/tminus-music/` (crate `tminus_music`)
> Goal: Document for synergy with swarm-anchor (Python multi-agent shared state)

---

## 0. Repository at a glance

```
tminus-music/
├── Cargo.toml          (1 dep: serde, uuid; no other deps)
├── README.md           (purpose, philosophy, "agents don't just react")
├── AGENT.md            (architectural intent + open questions)
├── LICENSE             (MIT)
└── src/
    └── lib.rs          (352 lines — single-file implementation)
```

Total Rust LOC ≈ **352** (small, single-file). All types `Serialize`/`Deserialize`. **~17 unit tests** at the bottom of `lib.rs`.

---

## 1. Purpose & Architecture

### 1.1 What it does

`tminus-music` is the **predict-and-confirm** primitive for multi-agent systems, framed in musical terms. The core insight:

> Subscribing once and confirming when time arrives is dramatically more message-efficient than polling repeatedly to detect an event.

The repo is single-file (`src/lib.rs:1-352`). It exposes:

- `MusicalEvent` — a predicted future event with type, beat-position, confidence, and `cr_impact` (causal/relevance score).
- `MusicalEventType` — 8-event enum: `ChordChange`, `KeyChange`, `TempoShift`, `DynamicsChange`, `Cadence`, `Modulation`, `Rest`, `NoteResolution`.
- `TMinusPredictor` — the prediction engine. Tracks `bpm`, `key`, `current_beat`, and a list of `MusicalEvent`s.
- `ProgressionDB` — four named `ChordProgression`s: `ii_v_i`, `twelve_bar_blues`, `random`, `chromatic`. Each has a `cr` (compression ratio / information density) and `sigma_above_random` (statistical distance from a uniform baseline).
- `MessageSavings` — proves the poll-vs-predict efficiency claim.

### 1.2 The core problem

Multi-agent systems poll to detect events. Each poll is a round-trip message. For events that **will definitely happen** (chord changes, deadlines, scheduled firings), subscribing once and confirming is ~10× cheaper. This repo is the canonical reference implementation of that pattern.

### 1.3 Where it fits in SuperInstance

This is the **time-prediction** primitive in the tminus ecosystem. Sister repos:

- `t-minus` (the *coordinator*: countdown + quorum)
- `t-minus-rs` (the *engine*: cron, deadlines, rate limiters)
- `lau-tminus` (the *perceiver*: typed event matching + precompiled scripts)
- `tick-engine` (the *clock*: BPM-adaptive scheduler)
- `terax-fleet-modules` (the *router + context*: model selection + PLATO tiles)

tminus-music is closest to `t-minus` (events) and `lau-tminus` (predictions) — but unlike t-minus it doesn't fire anything; it just predicts. Unlike lau-tminus it doesn't compile scripts; it just counts beats.

### 1.4 Architecture (one-liner per type)

- `MusicalEvent` — predicted event record: `id` (UUID), `event_type`, `predicted_at_beat`, `confirmed: bool`, `confidence: f64`, `cr_impact: f64` (per-type).
- `MusicalEventType` — closed enum of 8 musical event kinds; each kind has a fixed `cr_impact` (see §3).
- `MessageSavings` — `{ predictions_made, confirmations_sent, polling_equivalent, savings_ratio }`. `polling_equivalent = predictions_made * 10` (assumption: ~10 polls per prediction window).
- `ChordProgression` — `{ name, chords: Vec<String>, beats_per_chord, cr, sigma_above_random }`. `cr` ∈ [0, 1], `sigma_above_random` ∈ ℝ⁺.
- `TMinusPredictor` — main engine. Owns `events: Vec<MusicalEvent>` and counters.
- `ProgressionDB` — namespace with 4 constructor functions returning `ChordProgression` instances.

---

## 2. Public API

```rust
pub struct TMinusPredictor {
    pub bpm: f64,
    pub time_signature: (u8, u8),
    pub current_beat: f64,
    pub key: String,
    pub events: Vec<MusicalEvent>,
    predictions_made: u64,
    confirmations_sent: u64,
}

impl TMinusPredictor {
    pub fn new(bpm: f64, key: &str) -> Self;
    pub fn advance(&mut self, beats: f64) -> Vec<&MusicalEvent>;
    pub fn predict_next(&self) -> Option<&MusicalEvent>;
    pub fn countdown_beats(&self, event: &MusicalEvent) -> f64;
    pub fn countdown_seconds(&self, event: &MusicalEvent) -> f64;
    pub fn confirm(&mut self, event_id: Uuid) -> bool;
    pub fn add_prediction(&mut self, event_type: MusicalEventType,
                          beats_ahead: f64, confidence: f64);
    pub fn message_savings(&self) -> MessageSavings;
}
```

### 2.1 `advance(beats)` — the time-step

```rust
let old_beat = self.current_beat;
self.current_beat += beats;
self.events
    .iter()
    .filter(|e| e.predicted_at_beat >= old_beat && e.predicted_at_beat < self.current_beat)
    .collect()
```

Half-open interval `[old_beat, current_beat)`. Events whose predicted beat falls in this window are returned. Past-due events whose `predicted_at_beat < old_beat` are NOT re-triggered. This matches the implementation in `swarm_tminus.predictor`.

### 2.2 `confirm(event_id)` — single-shot ack

Returns `true` if confirmation succeeded (event was unconfirmed). Returns `false` if event was already confirmed OR doesn't exist. The two failure modes are indistinguishable to the caller — this is a minor API ergonomics issue (see §5).

### 2.3 `add_prediction` — register a prediction

```rust
pub fn add_prediction(&mut self, event_type: MusicalEventType,
                      beats_ahead: f64, confidence: f64)
```

Appends a new `MusicalEvent` with `predicted_at_beat = current_beat + beats_ahead`. Sets `cr_impact` based on event type via a `match`. Increments `predictions_made`.

Note: the function does NOT validate inputs (no check that `confidence ∈ [0,1]`, no check that `beats_ahead >= 0`). The Python port in `swarm_tminus.predictor` does validate.

### 2.4 `message_savings` — prove the efficiency claim

```rust
let polling_equivalent = self.predictions_made * 10;
let total_messages = self.predictions_made + self.confirmations_sent;
let savings_ratio = if polling_equivalent > 0 {
    1.0 - (total_messages as f64 / polling_equivalent as f64)
} else {
    0.0
};
```

The "10× polling" factor is hard-coded. For high-frequency events (1 prediction per second), the real ratio is closer to 60× (poll every 16ms). For low-frequency events (1 prediction per minute), 10× is generous. The choice of 10× is conservative.

---

## 3. Per-event-type `cr_impact` table

Each `MusicalEventType` has a fixed `cr_impact` (causal/relevance impact), set inside `add_prediction` via a match:

| Event Type | `cr_impact` |
|------------|-------------|
| ChordChange | 0.05 |
| KeyChange | 0.15 |
| TempoShift | 0.10 |
| DynamicsChange | 0.07 |
| Cadence | 0.12 |
| Modulation | 0.14 |
| Rest | 0.02 |
| NoteResolution | 0.06 |

These values are also used by the Python port (`swarm_tminus.predictor._CR_IMPACT`). The exact semantic of `cr_impact` is not documented in the repo — it's a per-type weight that presumably aggregates into an "information density" score for the progression. Used by the `ProgressionDB` summary stats but not in any control flow.

---

## 4. `ProgressionDB` — named chord progressions

Four progressions are pre-defined as constructor functions on `ProgressionDB`:

| Function | Chords | Beats/chord | `cr` | `sigma_above_random` |
|----------|--------|-------------|------|----------------------|
| `ii_v_i()` | `ii`, `V`, `I` | 4 | 0.94 | 6.5 |
| `twelve_bar_blues()` | 12 chords (I-IV-V in standard blues form) | 4 | 0.87 | 5.2 |
| `chromatic()` | 8 chromatic notes (`C` to `G`) | 2 | 0.62 | 2.1 |
| `random()` | 8 `?` placeholders | 4 | 0.31 | 0.0 |

The `cr` ordering (from test `test_cr_ordering`) is:
`random < chromatic < blues < ii_v_i`

Interpretation: a progression with higher `cr` is more "information-dense" — it has more predictable structure (lower entropy) than the random baseline. `ii_v_i` is the gold standard for jazz predictability.

---

## 5. Strengths, weaknesses, design choices

### Strengths

- **Single-file**: 352 lines. Easy to read end-to-end, easy to port.
- **No magic**: every computation is explicit. The `message_savings` formula is in the code, not behind a trait.
- **Musical framing as naming**: `cr_impact`, `chord_progression`, `sigma_above_random` — the music vocabulary makes the abstractions concrete. This is the same trick that makes `t-minus` (aerospace countdown) intuitive.

### Weaknesses

- **No input validation** in `add_prediction`. Negative `beats_ahead` or out-of-range `confidence` silently succeed.
- **`confirm` ambiguity**: cannot distinguish "already confirmed" from "not found". Caller can't tell what happened.
- **`time_signature` field is dead**: stored but never used. Default is `(4, 4)`. The Python port preserves the field for compat but it's still unused.
- **`key` field is dead**: stored but never used. Same as above.
- **No persistence**: events live in memory only. Restart loses state. The `Serialize`/`Deserialize` derives hint at JSON persistence planned but not implemented.
- **`cr_impact` is set but never read** by any public method. The Python port exposes it via `cr_impact(event_type)` but doesn't use it for scoring.

### Design choices (idiomatic to this codebase)

- **Half-open advance window** (`[old, new)`) — standard. Avoids double-triggering at exact boundaries.
- **`sigma_above_random`** — a z-score-style metric: how many standard deviations above random? The musical interpretation: `ii_v_i` is 6.5σ above random predictability.
- **Hard-coded polling factor of 10** — conservative, defensible. Could be made configurable.

---

## 6. Synergy with swarm-anchor / swarm-tminus

### 6.1 What ported cleanly to `swarm_tminus.predictor`

| Rust type | Python port | Notes |
|-----------|-------------|-------|
| `MusicalEvent` | `Prediction` | renamed; same shape |
| `MusicalEventType` | `EVENT_TYPES: tuple[str, ...]` | strings instead of enum; cleaner JSON |
| `TMinusPredictor` | `Predictor` | added input validation |
| `ProgressionDB` | 4 module functions (`ii_v_i()`, etc.) | same names |
| `MessageSavings` | `MessageSavings` | identical struct |

### 6.2 What DIDN'T port

- **Type-safety of `MusicalEventType` enum**: lost in Python. Mitigated by `EVENT_TYPES` whitelist + validation in `add_prediction`.
- **Inherent memory safety**: Python trades type safety for ergonomics.
- **`#[cfg(test)] mod tests`**: all 17 unit tests were rewritten as `unittest.TestCase` in `tests/test_predictor.py` (41 tests).

### 6.3 The 41 vs 17 test count

The Python port has 41 tests vs the Rust repo's 17 because:

1. **More boundary tests**: negative `bpm`, zero `bpm`, negative `beats_ahead`, etc.
2. **More progression tests**: each of the 4 progressions gets multiple assertions.
3. **More error-path tests**: invalid event types, invalid confidences, empty `predict_next`.
4. **A few tests added** in v0.2.0 for `add_progression()` and `add_prediction_in_seconds()` convenience methods.

### 6.4 Where this repo is *not* used

`tau-tminus` (Perceiver) uses `PredictedEvent`/`ActualEvent` enums but they're different from `MusicalEventType`. The musical types are tminus-music-specific. The Python port preserves them for fidelity but `swarm_tminus` exposes the strings (`EVENT_TYPES`) as the canonical surface.

---

## 7. Cross-references

| Concept | Synergizes with | How |
|---------|-----------------|-----|
| `TMinusPredictor.advance(beats)` | `tick_engine.TickSchedule.next_tick()` | both increment a clock; tminus-music advances beats, tick-engine advances time |
| `message_savings.savings_ratio` | `cast` in swarm-anchor | "do less" efficiency argument |
| `ProgressionDB.cr` | `Constraint cr` in `convergence-on-dawn` | both quantify "predictable structure" |
| `MusicalEvent.cr_impact` | `Othismos` constraint pressure (Π) | both weight discrete events |
| `time_signature` (unused) | `swarm_anchor.Heartbeat.status` cadence | both have a "rhythm" that isn't used |

---

## 8. Bug audit (carried forward)

From the swarm-tminus v0.2.0 audit (see `swarm-tminus/AUDIT_v0.2.0.md`):

- **`predictor.py`** has no major bugs. Validation is correct. Tests are comprehensive (41 tests).
- **Minor**: `confirm()` returns `False` for both "already confirmed" and "not found" — same as Rust.
- **Minor**: `time_signature` and `key` are stored but never used — same as Rust.

---

## 9. Reading order

1. `src/lib.rs:1-50` — types overview
2. `src/lib.rs:50-130` — `ProgressionDB`
3. `src/lib.rs:130-260` — `TMinusPredictor`
4. `src/lib.rs:260-352` — tests
5. Compare against `swarm_tminus.predictor` in `swarm-tminus/swarm_tminus/predictor.py`

---

*End of notes.*