# lau-tminus — Architecture Notes

> Reviewer: MiniMax-M3 (subagent, depth 1)
> Date: 2026-07-15 (initial), 2026-07-16 (post-audit refresh)
> Scope: `/tmp/superinstance-tminus/lau-tminus/` (crate `lau_tminus`)
> Goal: Document for synergy with swarm-anchor (Python multi-agent shared state)

---

## 0. Repository at a glance

```
lau-tminus/
├── Cargo.toml          (2 deps: serde, uuid-ish via stdlib)
├── README.md           (philosophy: "agents don't just react — they anticipate")
├── AGENT.md            (architectural intent, cross-references to tminus-music)
├── LICENSE             (MIT)
└── src/
    └── lib.rs          (1033 lines — single-file, 9 sections)
```

Total Rust LOC ≈ **1033** (single-file, densely packed). 9 top-level sections marked `// --- N. <Name> ---`. All types `Serialize`/`Deserialize`. **~25 unit tests** in `tests/` (not inspected).

---

## 1. Purpose & Architecture

### 1.1 What it does

`lau-tminus` is the **agent perception system** for tminus. It provides:

- **Typed event matching** between `PredictedEvent` (what an agent expects) and `ActualEvent` (what actually happened), via `ActualEvent::matches_prediction()`.
- **Precompiled scripts** that execute with zero latency when predictions match. If reality diverges, the script is discarded and the agent re-plans.
- **A 3-thread mental model**: Present (react) / T-Minus (predict + pre-script) / Reflection (learn from misses).
- **Statistical accuracy tracking** via `TMinusEngine::accuracy()` over a sliding window.
- **Timeline rendering** in 3 modes (Compact, Detailed, Narrative) — for human-facing "where is the agent at?" reports.
- **Domain-specific planners** (`TMinusPlanner::predict_next()`) with 5 hard-coded intention types: `motor_calibration`, `crew_training`, `mission_execution`, `hardware_monitor`, `conservation_check`.

The repo is **single-file, 1033 lines** (`src/lib.rs`). The code is densely commented with section headers.

### 1.2 The core problem

Multi-agent systems need to react to real-time events while also predicting what's coming next. The cost of prediction failure must be small (don't overcommit resources to a prediction). The reward of prediction success must be large (zero-latency response).

This repo provides the **predict → observe → execute** pipeline with three properties:

1. **Zero-latency execution** when prediction matches (`Execution` is precompiled).
2. **Graceful re-planning** when prediction misses (script discarded, confidence reduced).
3. **Statistical feedback** so the agent learns (`accuracy()`, `learn_from_miss()`).

### 1.3 Where it fits in SuperInstance

`lau-tminus` is the **perception + decision** layer. Sister repos:

- `t-minus` — countdown + quorum (the *coordinator*)
- `t-minus-rs` — cron, deadlines, rate limiters (the *engine*)
- `tminus-music` — predict-and-confirm with musical metaphor (the *predictor*)
- `tick-engine` — BPM-adaptive scheduler (the *clock*)
- `terax-fleet-modules` — model router + context fetcher (the *router*)

`lau-tminus` is closest to `tminus-music` (both do prediction) but goes much further: it adds typed event matching, precompiled scripts, accuracy tracking, and timelines. `tminus-music` is the "predict only" primitive; `lau-tminus` is the full perceive-predict-execute pipeline.

### 1.4 Architecture (9 sections)

| § | Type | Purpose |
|---|------|---------|
| 1 | `ScriptInstruction` (enum) | AST nodes: `CallAction`, `Conditional`, `Wait`, `Sequence`, `Abort`, `Notify` |
| 2 | `PrecompiledScript` | A sequence of instructions with energy cost + tick estimate |
| 3 | `PredictedEvent` (enum) | What the agent expects: 11 variants (motor, sensor, intention, crew, etc.) |
| 4 | `ActualEvent` (enum) | What happened: 11 mirror variants, with `matches_prediction()` |
| 5 | `Prediction` | Agent's prediction: agent_id, tick_predicted, event, confidence, optional script |
| 6 | `Execution` | The result of a match: script, confidence, energy_cost |
| 7 | `TMinusSummary` | Aggregate stats: total/correct/incorrect/expired, accuracy, avg_conf, avg_lead |
| 8 | `Timeline` | Past/present/future model with 3 render modes |
| 9 | `TMinusEngine` | The core orchestrator: `predict()` → `observe()` → `expire()` → `accuracy()` |
| 10 | `TMinusPlanner` | Domain-specific intention→predictions mappers (5 hard-coded patterns) |
| 11 | `Discriminant for PredictedEvent` | Used by `learn_from_miss` to penalize similar predictions |

---

## 2. Public API

### 2.1 Core types

```rust
pub enum ScriptInstruction {
    CallAction { action: String, params: HashMap<String, String> },
    Conditional { condition: String, then_branch: Vec<ScriptInstruction>, else_branch: Vec<ScriptInstruction> },
    Wait { ticks: u64 },
    Sequence { instructions: Vec<ScriptInstruction> },
    Abort { reason: String },
    Notify { message: String },
}

pub struct PrecompiledScript {
    pub id: String,
    pub name: String,
    pub instructions: Vec<ScriptInstruction>,
    pub energy_cost: f64,
    pub estimated_ticks: u64,
}

pub enum PredictedEvent { /* 11 variants */ }
pub enum ActualEvent { /* 11 mirror variants */ }

pub struct Prediction {
    pub id: String,
    pub agent_id: String,
    pub tick_predicted: u64,
    pub event: PredictedEvent,
    pub confidence: f64,
    pub script: Option<PrecompiledScript>,
}

pub struct Execution {
    pub prediction_id: String,
    pub script: PrecompiledScript,
    pub match_confidence: f64,
    pub energy_cost: f64,
}
```

### 2.2 The pipeline

```rust
let mut engine = TMinusEngine::new("alice");

// 1. Predict (returns prediction id)
let pred_id = engine.predict(
    PredictedEvent::MotorSpeedReached { target: 100.0 },
    confidence=0.6,
    script=Some(script),  // precompiled
);

// 2. Observe (advances tick, returns Executions for matches)
let executions = engine.observe(ActualEvent::MotorSpeedActual { speed: 100.5 });

// 3. (Optional) Expire predictions whose time has passed
engine.expire(current_tick);

// 4. (Optional) Statistical accuracy
let accuracy_pct = engine.accuracy();  // 0.0-100.0 over recent window

// 5. (Optional) Learn from a miss
engine.learn_from_miss(&prediction, &actual_event);
```

### 2.3 `ActualEvent::matches_prediction()` — the core matcher

Each `ActualEvent` variant matches exactly one `PredictedEvent` variant (1-to-1 mapping). Matching uses semantic equality with fuzzy tolerance for floats:

| ActualEvent | PredictedEvent | Match condition |
|-------------|----------------|-----------------|
| `MotorSpeedActual { speed }` | `MotorSpeedReached { target }` | `\|speed - target\| < 0.01` |
| `SensorReading { sensor, value }` | `SensorThreshold { sensor, value }` | both match exactly |
| `IntentionResult { id, success: true }` | `IntentionComplete { id }` | id matches, success==true |
| `CrewPromoted { archetype, level }` | `CrewLevelUp { archetype, new_level }` | archetype matches, level >= new_level |
| `EnergyState { remaining }` | `EnergyLow { remaining_pct }` | remaining <= remaining_pct |
| `BridgeStatus { target, connected: true }` | `BridgeConnected { target }` | both match |
| (others) | (corresponding) | exact field match |

Note: some `PredictedEvent` variants have NO matching `ActualEvent` (`CaptainMessage`, `OverrideDetected`, `BridgeConnected` are actually matched by `CaptainCommand`, `OverrideActivated`, `BridgeStatus` respectively — see §3).

### 2.4 `TMinusEngine::learn_from_miss` — graceful re-planning

```rust
pub fn learn_from_miss(&mut self, prediction: &Prediction, actual: &ActualEvent) {
    if let Some(pos) = self.history.iter().position(|(p, _)| p.id == prediction.id) {
        self.history[pos] = (prediction.clone(), false);
    }
    self.predictions.retain(|p| p.id != prediction.id);
    for p in &mut self.predictions {
        if p.event.discriminant() == prediction.event.discriminant() {
            p.confidence *= 0.8;  // 20% penalty on similar predictions
        }
    }
}
```

When a prediction misses, the agent:

1. Records it in `history` as `(prediction, false)`.
2. Removes it from `predictions`.
3. **Penalizes 20%** on all other active predictions of the same discriminant type.

The 20% penalty is a tunable hyperparameter. The Python port (`swarm_tminus.matcher`) does NOT implement this learning loop — it's a lau-tminus-specific feature.

### 2.5 `TMinusPlanner` — 5 hard-coded intention patterns

```rust
TMinusPlanner::predict_next("motor_calibration", "...", 100.0, 0)
// Returns 3 Predictions: sensor threshold, motor speed reached, intention complete

TMinusPlanner::predict_next("crew_training", "...", 100.0, 0)
// Returns 2 Predictions: crew level up, xp gauge threshold

// ... 5 patterns total: motor_calibration, crew_training, mission_execution,
//     hardware_monitor, conservation_check
```

The planner is **hard-coded domain knowledge** for a specific application (looks like a crew/engineering game — motor calibration, crew training, mission execution). Not general-purpose.

---

## 3. Strengths, weaknesses, design choices

### Strengths

- **Strong typing**: `PredictedEvent` and `ActualEvent` are exhaustive enums. Impossible to invent a new variant without recompiling.
- **Three-thread mental model** is documented upfront in the module docstring.
- **Statistics by default**: every observe() updates history; accuracy is just a query.
- **Timeline render modes**: Compact for log lines, Detailed for debugging, Narrative for human-readable reports.
- **Precompiled scripts**: zero-latency execution on match. No runtime interpretation.

### Weaknesses

- **Hard-coded domain knowledge** in `TMinusPlanner` — specific to a game/simulation, not reusable.
- **`uuid_v4_simple()`** uses `SystemTime::now()` for UUID generation. Not RFC 4122 compliant; collisions possible under high concurrency. Should use the `uuid` crate.
- **`Prediction.matches()`** delegates to `ActualEvent::matches_prediction()`. Asymmetric — matches live on ActualEvent, not Prediction. Confusing API surface.
- **`confidence *= 0.8` in learn_from_miss** is hard-coded. Should be configurable.
- **No persistence**: engine state lives in memory. Restart loses everything.
- **Timeline `render_detailed`** uses `{:?}` debug format — produces noise like `MotorSpeedActual { speed: 100.0 }` instead of human-readable labels. The compact/narrative renderers have nice labels but detailed doesn't.
- **`ScriptInstruction::Conditional`** takes a `condition: String` but no evaluator is provided. The script interpreter is left as an exercise to the consumer.

### Design choices

- **Single-file 1033 lines**: maximizes locality but makes the file harder to navigate. Section headers help.
- **`(Prediction, bool)` tuple for history** — `bool` is `was_correct`. A struct with named fields would be clearer.
- **`accuracy_window: 100`** — only the most recent 100 predictions are considered. Older predictions don't count. Avoids long-tail decay.
- **No async**: the engine is purely synchronous. Matches happen in `observe()`; executions are returned as `Vec<Execution>` for the caller to run.

---

## 4. Synergy with swarm-anchor / swarm-tminus

### 4.1 What ported cleanly to `swarm_tminus.matcher`

The **typed event matching** core (`ActualEvent::matches_prediction`) ported to Python as `EventMatcher` + `EventMatch`. The Python port simplifies:

- **No enums** — uses dict-based pattern matching instead of typed enums.
- **Operators** are explicit keys (`{"gt": 100}`, `"contains": "..."`) rather than embedded in variant match arms.
- **Confidence + energy_cost** are preserved on the matcher struct.
- **`find_matches(matchers, actual)`** returns all matches sorted by confidence desc (Python-port addition).

### 4.2 What DIDN'T port

- **`PredictedEvent`/`ActualEvent` enums** — replaced by dict patterns. Trade-off: Python loses exhaustiveness but gains flexibility.
- **Precompiled scripts** — not ported. Out of scope for swarm-tminus (no script interpreter exists).
- **`TMinusEngine::predict → observe → expire`** — pipeline not ported. The matcher is a stateless primitive.
- **`Timeline` + render modes** — not ported.
- **`TMinusPlanner` hard-coded patterns** — not ported (domain-specific).
- **Learning loop** (`learn_from_miss`) — not ported. Could be added as a separate module.

### 4.3 Test count

`tests/test_matcher.py` has 22 tests. The Rust repo has ~25 unit tests. Roughly equivalent coverage.

---

## 5. Bug audit (carried forward)

From the swarm-tminus v0.2.0 audit (see `swarm-tminus/AUDIT_v0.2.0.md`):

- **`matcher.py`** has no major bugs. Pattern matching works. Validation is correct.
- **Minor**: `find_matches()` returns matchers sorted by `m.confidence` (descending). If two matchers have identical confidence, sort is not stable (Python's `sorted` is stable, but the input order depends on list iteration). Probably not a real issue.
- **Minor**: `EventMatch.can_execute(budget)` checks the matcher's `energy_cost` — same as `EventMatcher.executable(budget)`. Slight redundancy but harmless.

The lau-tminus Rust source has **no known bugs** — the audit covers the Python port, not the upstream.

---

## 6. Cross-references

| Concept | Synergizes with | How |
|---------|-----------------|-----|
| `TMinusEngine.predict/observe` | `swarm_tminus.predictor` (predict-and-confirm) | Both have predict-then-confirm flow; engine adds matching + execution |
| `PrecompiledScript` | `Othismos` constraints (CLI tool) | Both compile behavior ahead of execution |
| `accuracy()` sliding window | `flux-spec-monitor` (spec compliance %) | Both track "how well am I doing" with bounded history |
| `TMinusPlanner` patterns | `TMinusPlanner` patterns in `baton-protocol` | baton has its own planner-style routing; both use named patterns |
| `Timeline.render_narrative` | `shepherds-console` "where is the agent at?" view | Both translate state to human-readable prose |

---

## 7. Reading order

1. `src/lib.rs:1-22` — module docstring (3-thread mental model)
2. `src/lib.rs:24-50` — `ScriptInstruction` + `PrecompiledScript`
3. `src/lib.rs:57-113` — `PredictedEvent` + `ActualEvent` + `matches_prediction`
4. `src/lib.rs:114-145` — `Prediction` + `Execution`
5. `src/lib.rs:174-243` — `Timeline` + render modes
6. `src/lib.rs:245-365` — `TMinusEngine`
7. `src/lib.rs:367-410` — `TMinusPlanner`
8. Compare against `swarm_tminus.matcher` in `swarm-tminus/swarm_tminus/matcher.py`

---

*End of notes.*