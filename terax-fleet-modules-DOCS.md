# terax-fleet-modules — Architecture Notes

> Reviewer: MiniMax-M3 (subagent, depth 1/1)  
> Date: 2026-07-15  
> Scope: `/tmp/superinstance-tminus/terax-fleet-modules/`  
> Goal: Document for synergy with swarm-anchor (Python multi-agent shared state)

---

## 1. Purpose & Architecture

**terax-fleet-modules** (`@superinstance/fleet-modules`, version 0.1.0 per `package.json:2-3`) is a small, dependency-free **TypeScript client library** (~104 LOC across 4 source files + 1 React hook) that bridges the **Terax ADE** (Agent Development Environment) UI to two backend fleet services and a model router. It is the *context-and-modeling* layer of the SuperInstance `tminus` ecosystem, distinct from (and complementary to) the Rust `t-minus-rs` crate which handles *temporal* primitives. The package contains exactly four concerns split across four files (`README.md:14-20`): a **PLATO tile bridge** (`plato-bridge.ts:1-45`) for the persistent-memory Q&A service on `localhost:8847`; a **Visual Mesh client** (same file, port `8400`) for image-grounded memory tiles; a **casting-call** model router (`casting-call.ts:1-19`) that maps a task name to a provider/model/confidence triple; and a **context fetcher** (`context-fetcher.ts:1-21`) that fans out to both, settles gracefully on partial failure, and exposes a `formatTilesAsContext` prompt-assembly helper. A React 18+ hook `useFleetContext` (`hooks/useFleetContext.ts:4-14`) wraps the fetcher for component-style consumption. `index.ts:1-4` re-exports the entire surface as a single barrel.

The core problem the repo solves is **federating distributed fleet memory into an LLM prompt context with model-aware routing** — i.e. an agent UI needs to (a) ask the fleet "what do we already know about this room/topic?", (b) turn that into a string suitable for an AI prompt, and (c) decide which model is best suited for the task. Where it fits in the broader SuperInstance ecosystem is as the **front-end glue** between the browser/node-side Terax ADE and the backend services (PLATO, Visual Mesh, Keeper on port `8900`) — see `plato-bridge.ts:1-3` for the hardcoded service URLs. Sibling `tminus` repos that share this neighborhood are the Rust time-primitives (`t-minus-rs`), the music/time-music crate (`tminus-music`), `tick-engine`, `lau-tminus`, and `t-minus` proper — all of which live in the *temporal* layer, while terax-fleet-modules sits one layer up at the *spatial/contextual* layer that *feeds into* (and is consulted by) temporal agents before T-zero.

There are **zero runtime dependencies** declared in `package.json` (no `dependencies` block; only `peerDependencies` for `react >=18` and `typescript >=4.5`, see `package.json:13-16`) — the entire implementation is plain `fetch()` and `AbortSignal.timeout()` per `README.md:22-23` and `plato-bridge.ts:21-24`. This makes the package trivially portable to any JS runtime (browser, Node 18+, Deno, Bun) and to any Python binding strategy (subprocess + JSON, WASM, or direct port of the small surface). The package is distributed either by file-copy (`README.md:5-8`) or as an npm dependency (`README.md:8`).

---

## 2. Public API Surface

The package's public surface is the union of `index.ts:1-4` re-exports — every `export` from the four source files plus the hook. Total: **2 interfaces + 2 types + 1 interface + 6 functions + 1 hook = 12 public symbols**.

### 2.1 From `plato-bridge.ts`

| Item | Signature | Purpose |
|---|---|---|
| `PlatoTile` | `interface PlatoTile { domain: string; question: string; answer: string; confidence: number; source?: string; tags?: string[]; _hash?: string }` | Q&A memory record persisted by PLATO service (`plato-bridge.ts:3-10`) |
| `VisualTile` | `interface VisualTile { tile_id: string; text_abstract: string; room: string; p48_direction: number; valid_until: number; image_name: string; similarity?: number }` | Image-grounded memory tile from Visual Mesh service (`plato-bridge.ts:12-19`) |
| `submitTile` | `(tile: PlatoTile) => Promise<{tile_id: string; status: string}>` | POST a Q&A tile to `${PLATO_URL}/submit` (`plato-bridge.ts:26-30`) |
| `queryTiles` | `(room: string) => Promise<{tiles: PlatoTile[]; tile_count: number}>` | GET all tiles in a named room from `${PLATO_URL}/room/${room}` (`plato-bridge.ts:32-34`) |
| `getH1Report` | `() => Promise<any>` | GET `${VISUAL_MESH_URL}/visual/H1` — returns untyped Visual Mesh report (`plato-bridge.ts:36-38`). **Orphan**: declared and exported but not consumed by any other module in this package (verified via grep — only `plato-bridge.ts` references it). |
| `getFleetStatus` | `() => Promise<{plato: boolean; visual_mesh: boolean; keeper: boolean}>` | Parallel health-check of three services with 1.5 s per-call timeout (`plato-bridge.ts:40-45`) |

> **Note (non-exported internal):** `fetchJson(url, opts?)` at `plato-bridge.ts:21-24` is the private HTTP helper that all four functions route through. It enforces a 5 s `AbortSignal.timeout(5000)` and throws on non-2xx with `HTTP {status}: {body}` as the message. This helper is **not exported**; if a Python wrapper wants consistent error semantics it should re-implement the same shape.

> **Module-level constants** (also non-exported, `plato-bridge.ts:1-2`): `PLATO_URL = 'http://localhost:8847'`, `VISUAL_MESH_URL = 'http://localhost:8400'`. Keeper is hardcoded inline at `plato-bridge.ts:44` as `http://localhost:8900/status`. **None of these are configurable from outside the file** — a Python wrapper will need to inject them as constructor/config args.

### 2.2 From `casting-call.ts`

| Item | Signature | Purpose |
|---|---|---|
| `CastingRequest` | `interface CastingRequest { task: string; granularity?: string; depth?: string }` | Input to the model router — `task` is the only required field (`casting-call.ts:1`) |
| `CastingResult` | `interface CastingResult { provider: string; model: string; confidence: number; rationale: string }` | Output of the model router — provider/model pair + confidence + human-readable rationale (`casting-call.ts:2`) |
| `selectModel` | `(request: CastingRequest) => Promise<CastingResult>` | Look up `MAP[request.task]`, fall back to `MAP.code_review` if unknown (`casting-call.ts:17-19`) |

> **⚠️ Bug — non-compilable type reference.** Line 4 of `casting-call.ts` reads:
> ```typescript
> const MAP: Record<string, CastringResult> = { ... }
> ```
> `CastringResult` is misspelled — the correct interface name is `CastingResult` (declared at `casting-call.ts:2`). Under `tsconfig.json:4` strict mode, this will fail `npm run typecheck`. **Verified the typo exists in the source as-is.** Also: `MAP` itself is **module-private** (not exported), so even a working build hides the entire routing table from consumers. A Python wrapper that wants to introspect or override the table will need to either (a) re-declare its own copy, or (b) wait for the upstream to export the dict.

### 2.3 From `context-fetcher.ts`

| Item | Signature | Purpose |
|---|---|---|
| `FleetContext` | `interface FleetContext { relevantTiles: PlatoTile[]; fleetHealth: {plato: boolean; visual_mesh: boolean; keeper: boolean} }` | Bundle of "tiles for a room" + "fleet health snapshot" (`context-fetcher.ts:3-6`) |
| `fetchFleetContext` | `(room: string) => Promise<FleetContext>` | Fan-out to `queryTiles` + `getFleetStatus` via `Promise.allSettled`; degrade gracefully on partial failure (`context-fetcher.ts:8-15`) |
| `formatTilesAsContext` | `(tiles: PlatoTile[]) => string` | Pure formatter — render `PlatoTile[]` as bullet-style `- Q: ...\n  A: ...` lines; returns `''` on empty input (`context-fetcher.ts:17-20`) |

### 2.4 From `hooks/useFleetContext.ts`

| Item | Signature | Purpose |
|---|---|---|
| `useFleetContext` | `(room: string) => { context: FleetContext \| null; loading: boolean; error: string \| null; refresh: () => void }` | React 18+ hook; manages fetch lifecycle with cancellation guard; re-fetches when `room` changes via `useEffect` dep array (`hooks/useFleetContext.ts:4-14`) |

> **⚠️ Bug — `refresh()` does not refetch.** `hooks/useFleetContext.ts:13` defines `refresh: () => setLoading(true)` — it sets the loading flag but does **not** call `fetchFleetContext(room)` again. This is a broken contract: a consumer expecting `refresh()` to force a refetch will silently observe `loading=true → false` with stale `context`. The fix is to extract the fetch into a callable and call it from both `useEffect` and `refresh`.

### 2.5 From `index.ts`

The barrel re-export at `index.ts:1-4`:
```typescript
export * from './plato-bridge';
export * from './casting-call';
export * from './context-fetcher';
export * from './hooks/useFleetContext';
```

No additional symbols; no aggregation logic.

---

## 3. Key Data Structures (full definitions)

### 3.1 `PlatoTile` — persistent Q&A memory record (`plato-bridge.ts:3-10`)

```typescript
export interface PlatoTile {
  domain: string;        // topic/namespace (free-text)
  question: string;      // the canonical Q this tile answers
  answer: string;        // the canonical A
  confidence: number;    // 0..1 confidence the answer is correct (range not enforced by TS)
  source?: string;       // optional provenance / author
  tags?: string[];       // optional tag list for filtering
  _hash?: string;        // optional content hash, set by PLATO service on insert
}
```

**Purpose:** the unit of long-term memory in PLATO. A tile is *one* Q&A pair with provenance metadata and a confidence score. Tiles are organized into named "rooms" — `queryTiles(room)` retrieves all tiles in a room (`plato-bridge.ts:32-34`). The `_hash` field is conventionally prefixed with `_` to suggest "service-managed, not user-set"; it's optional in the type and is likely populated by the backend on `submitTile` rather than by callers.

### 3.2 `VisualTile` — image-grounded memory tile (`plato-bridge.ts:12-19`)

```typescript
export interface VisualTile {
  tile_id: string;        // PLATO-assigned id (string, not number — see §3.3 contrast)
  text_abstract: string;  // short text description of the image content
  room: string;           // belongs-to room (same naming convention as PlatoTile)
  p48_direction: number;  // 24-direction compass code (0..47) — orientation of camera/scene
  valid_until: number;    // Unix-epoch expiry (TTL semantic — tile is stale after this)
  image_name: string;     // filename / path to the underlying image blob
  similarity?: number;    // optional 0..1 relevance score (set on retrieval)
}
```

**Purpose:** image-grounded counterpart of `PlatoTile`. Notable fields: `valid_until` (Unix timestamp) gives each visual tile a TTL — this is the **only time-shaped field in the entire repo**. `p48_direction` is a 24-direction compass encoding (48 slots, presumably to capture the heading-from-camera). **Orphan warning:** this interface is declared and exported but, as of this writing, is only imported once (`context-fetcher.ts:1`) and that import is **unused inside `context-fetcher.ts`** — verified via grep. The Visual Mesh data flow is therefore not yet wired into the context pipeline; `getH1Report` returns `any` (`plato-bridge.ts:38`) and is the only call site that touches Visual Mesh.

### 3.3 `CastingRequest` / `CastingResult` — model-router I/O (`casting-call.ts:1-2`)

```typescript
export interface CastingRequest { task: string; granularity?: string; depth?: string; }
export interface CastingResult { provider: string; model: string; confidence: number; rationale: string; }
```

**Purpose:** `CastingRequest` is the agent's intent description; `CastingResult` is the model's identity + selection confidence. The `task` field is the routing key into the `MAP` dict (`casting-call.ts:4-15`). The two optional fields — `granularity` and `depth` — are **declared but never read** by `selectModel` (`casting-call.ts:17-19`); they're hooks for a future richer-routing implementation that doesn't exist yet. The `confidence` on `CastingResult` is **not** a measure of how well the model performed on the task; it's a static, hand-curated trust score for the *pairing* of `(task → model)` — see the values 0.73–0.91 in the MAP (`casting-call.ts:6-15`).

### 3.4 `MAP` — the routing table (`casting-call.ts:4-15`, **module-private**)

```typescript
const MAP: Record<string, CastringResult> = {  // [sic — see §2.2 bug]
  code_review:         { provider: 'zai',        model: 'glm-5.1',                    confidence: 0.89, rationale: 'Reasoning model for code review' },
  deep_reasoning:      { provider: 'zai',        model: 'glm-5.1',                    confidence: 0.91, rationale: 'Best reasoning model' },
  architecture:        { provider: 'zai',        model: 'glm-5.1',                    confidence: 0.85, rationale: 'Structured design' },
  creative:            { provider: 'deepinfra',  model: 'Bytedance/Seed-2.0-mini',    confidence: 0.82, rationale: 'Creative breadth' },
  research:            { provider: 'deepinfra',  model: 'Bytedance/Seed-2.0-mini',    confidence: 0.78, rationale: 'Divergent thinking' },
  quick_fix:           { provider: 'zai',        model: 'glm-4.7',                    confidence: 0.75, rationale: 'Fast iteration' },
  fast_implementation: { provider: 'zai',        model: 'glm-4.7',                    confidence: 0.73, rationale: 'Fast implementation' },
  arithmetic:          { provider: 'deepinfra',  model: 'Bytedance/Seed-2.0-mini',    confidence: 0.89, rationale: 'Arithmetic precision' },
  verification:        { provider: 'deepinfra',  model: 'Bytedance/Seed-2.0-mini',    confidence: 0.86, rationale: 'Pattern verification' },
  visual_memory:       { provider: 'zai',        model: 'glm-5.1',                    confidence: 0.80, rationale: 'Visual reasoning' },
};
```

**Purpose:** the **casting-call routing table** — a static dict mapping `task` strings to `(provider, model, confidence, rationale)` tuples. Two providers are used: `zai` (with `glm-5.1` for deep reasoning / code / architecture / visual, and `glm-4.7` for fast iteration) and `deepinfra` (with `Bytedance/Seed-2.0-mini` for creative / research / arithmetic / verification). Note: the TOOLS.md workspace guide (`TOOLS.md:5-22`) lists `ByteDance/Seed-2.0-mini` (no second `d`); this repo uses `Bytedance/Seed-2.0-mini`. The two providers are: `zai` models (which don't appear in TOOLS.md's DeepInfra-only list) and `deepinfra` DeepInfra models. `selectModel` does a hash lookup on `request.task` with a **silent fall-through to `MAP.code_review`** for unknown keys (`casting-call.ts:18`) — no error, no warning.

### 3.5 `FleetContext` — fetch result bundle (`context-fetcher.ts:3-6`)

```typescript
export interface FleetContext {
  relevantTiles: PlatoTile[];
  fleetHealth: { plato: boolean; visual_mesh: boolean; keeper: boolean };
}
```

**Purpose:** the structured payload an agent UI consumes after `fetchFleetContext(room)`. Two slots: the tiles for the given room, and a boolean triple indicating which backend services were reachable at fetch time. The `fleetHealth` shape is **literally duplicated** from `getFleetStatus`'s return type at `plato-bridge.ts:42` — a small DRY violation (no shared type alias) but functionally fine.

---

## 4. Integration Points

### 4.1 What this repo consumes (deps, other tminus repos, fleet ecosystem)

| Consumes | Where | Notes |
|---|---|---|
| PLATO service at `http://localhost:8847` | `plato-bridge.ts:1` (`PLATO_URL`) | Persistent Q&A memory. `/submit` (POST), `/room/:room` (GET) |
| Visual Mesh service at `http://localhost:8400` | `plato-bridge.ts:2` (`VISUAL_MESH_URL`) | Visual memory. `/visual/H1` (GET), `/status` (GET) |
| Keeper service at `http://localhost:8900` | `plato-bridge.ts:44` (inline) | Health-check only. `/status` (GET) |
| `react >= 18` (peer dep) | `package.json:14` | **Only used by `hooks/useFleetContext.ts:2`** (imports `useState`, `useEffect`). The non-hook exports do NOT require React. |
| `typescript >= 4.5` (peer dep) | `package.json:15` | For `npm run typecheck` / `npm run build` per `package.json:5-7` |

**Sibling tminus repos (consumed by association, not by import):** `t-minus-rs` (Rust time primitives), `t-minus` (Rust core), `tminus-music`, `tick-engine`, `lau-tminus`. None of these are referenced by file or path from within terax-fleet-modules — verified by grep across the package. The connection is *architectural* (the Terax ADE wraps all of them) rather than *import-graph*.

### 4.2 What consumes this repo (likely users)

Based on the README install instructions (`README.md:5-12`) and the React-hook surface, the consumers are:

1. **Terax ADE frontend** (browser) — uses `useFleetContext` to display fleet state and `formatTilesAsContext` to assemble LLM prompts in chat-style UIs.
2. **Terax ADE backend** (Node 18+) — uses `submitTile`, `queryTiles`, `getFleetStatus`, `getH1Report`, `fetchFleetContext`, `selectModel` directly (non-React APIs). The `Promise`-returning shapes and the bare `fetch()` (`plato-bridge.ts:21-24`) are isomorphic between browser and Node 18+.
3. **Other fleet modules in the SuperInstance ecosystem** — could `@superinstance/fleet-modules` import this package as a dep.

### 4.3 CLI surface

**None.** There is no `bin` field in `package.json:1-12`, no CLI script, no `main` execution path. The package is library-only. `install.sh` (`install.sh:1-20`) and `uninstall.sh` (`uninstall.sh:1-5`) are developer-setup helpers (`npm link`) — not user-facing CLIs. The two scripts in `package.json:5-7` are `typecheck` and `build`, both `tsc`-based.

### 4.4 Wire formats / messages

All wire formats are **JSON over HTTP**:

| Direction | Endpoint | Method | Request body | Response body |
|---|---|---|---|---|
| Out → PLATO | `${PLATO_URL}/submit` | POST | `JSON.stringify(PlatoTile)` (`plato-bridge.ts:28-29`) | `{tile_id: string, status: string}` (inferred from destructure at `plato-bridge.ts:26`) |
| Out → PLATO | `${PLATO_URL}/room/${room}` | GET | none | `{tiles: PlatoTile[], tile_count: number}` (`plato-bridge.ts:32-34`) |
| Out → Visual Mesh | `${VISUAL_MESH_URL}/visual/H1` | GET | none | `any` (untyped — `plato-bridge.ts:38`) |
| Out → all 3 | `:port/status` | GET | none | boolean OK flag (consumed but never parsed beyond `.ok`) |

**HTTP semantics:** `fetchJson` (`plato-bridge.ts:21-24`) enforces a 5 s `AbortSignal.timeout(5000)` and throws `Error("HTTP {status}: {body}")` on non-2xx. The three `getFleetStatus` health checks use a separate, shorter 1.5 s timeout (`plato-bridge.ts:43`) and swallow errors via try/catch (returning `false`). **All errors surface as raw strings, no structured error types.**

---

## 5. Tests & Behaviors

### 5.1 Tests

**There are zero tests.** Verified:
- No `tests/` or `__tests__/` directory (`ls -la` shows only `hooks/` and `runs/`).
- No `test` script in `package.json:5-7` — only `typecheck` and `build`.
- No `.test.ts` or `.spec.ts` files in the package (verified via grep for `describe(`/`it(`/etc — zero hits).
- No CI config (`.github/` is absent — `ls -la` of repo root shows only `.git/`, `hooks/`, `runs/`, plus source files).

The package's only quality gate is `npm run typecheck` (`package.json:6`), which **would currently fail** on the `CastringResult` typo at `casting-call.ts:4` if anyone actually ran it — see §2.2. This suggests the package has never been built/tested in CI since the typo was introduced.

### 5.2 Notable behaviors

1. **Silent fall-through in `selectModel`** (`casting-call.ts:18`): unknown `task` returns `MAP.code_review` without error. A typo like `selectModel({task: 'code-reivew'})` returns the same result as `selectModel({task: 'code_review'})`. No warning, no telemetry. **Edge case: silent.**
2. **Graceful degradation in `fetchFleetContext`** (`context-fetcher.ts:8-15`): uses `Promise.allSettled` and converts each settled-rejection into a safe default — `[]` for tiles, `{plato: false, visual_mesh: false, keeper: false}` for health. **Edge case: handled well.**
3. **Hardcoded service URLs** (`plato-bridge.ts:1-3, 44`): not configurable from outside the module. Consumers cannot point at a different PLATO host without editing source. **Edge case: unhandled.**
4. **Hardcoded timeouts** (`plato-bridge.ts:22, 43`): 5 s for fetches, 1.5 s for health checks. No env var override, no config. **Edge case: unhandled.**
5. **`fetchJson` throws on non-2xx with body-in-message** (`plato-bridge.ts:23`): the error path is `await resp.text()` which reads the body fully — fine for small error bodies, but on a 5xx with a large HTML error page this could be slow / memory-heavy. **Edge case: minor.**
6. **`getFleetStatus` is not in `Promise.allSettled`** (`context-fetcher.ts:11` uses allSettled, but `getFleetStatus` is called *inside* the same wrapper — its 1.5 s try/catch at `plato-bridge.ts:43` is the actual error guard, and `Promise.allSettled` is the second guard. **Defense in depth, not a bug.**
7. **Unused imports** (`context-fetcher.ts:1`): `VisualTile` is imported but never referenced in the body. **Build will warn under `noUnusedLocals` if enabled; tsconfig.json doesn't enable it explicitly.**
8. **Orphan exports**: `VisualTile` (`plato-bridge.ts:14`) and `getH1Report` (`plato-bridge.ts:38`) are exported but not consumed anywhere in the package — they exist for external callers, presumably.
9. **License mismatch**: `package.json:11` says `"license": "Apache-2.0"`, but the `LICENSE` file is MIT (`LICENSE:1-3` and `git log` shows commit `154062a Add MIT LICENSE`). **Pick one before publishing.**
10. **`runs/summary.json`** (`runs/summary.json:1-13`): an artifact whose contents reference `/tmp/MemEye/config/...` paths and `brand_memory_test`/`social_chat_memory_test`/`card_playlog_test` results — this is **not related to this repo**. It looks like a stray MemEye evaluation run dropped into the wrong folder. Not loaded by any source file (verified via grep). **Should be removed or moved.**

---

## 6. The "synergy with swarm-anchor" verdict

**swarm-anchor** is the target Python multi-agent shared-state substrate. It almost certainly provides a shared registry / blackboard / pub-sub bus for agents to coordinate through. What terax-fleet-modules adds to that picture is **context assembly and model routing** — the *front-of-loop* primitives that an agent invokes *before* it thinks, and the *casting-call* policy that decides *which* thinker to engage. Notably, **this repo contains zero time/cron/deadline primitives** — it is the *spatial/contextual* complement to `t-minus-rs`'s *temporal* primitives. The two together with swarm-anchor form a complete agent loop: `[fetch context → pick model → set deadline → think → cancel deadline]` (where `terax-fleet-modules` owns steps 1–2, `t-minus-rs` owns steps 3+5).

### 6.1 What terax-fleet-modules **adds** over swarm-anchor

1. **A federated, room-scoped memory fetch** with graceful partial degradation (`context-fetcher.ts:8-15`). swarm-anchor can store tiles but doesn't ship a pre-built "fetch all tiles for room X, settle gracefully if PLATO is down, return empty list on failure" pipeline.
2. **The `MAP` routing table** (`casting-call.ts:4-15`) — a curated, confidence-scored mapping from intent to provider/model. swarm-anchor likely won't ship a model router; even if it did, the curated confidence scores (0.73–0.91 range, rationale strings) are valuable operational data.
3. **A canonical prompt-context formatter** (`context-fetcher.ts:17-20`) — `formatTilesAsContext(tiles)` produces a stable `- Q: ...\n  A: ...` string. swarm-anchor agents will repeatedly need this exact conversion; centralizing it avoids prompt-shape drift across agents.
4. **A pluggable model-routing identity** (`CastingResult.provider + .model`) — the agent gets back a tuple it can hand to whatever LLM client it uses. swarm-anchor doesn't own "which provider is *zai*"; this repo does.
5. **A fleet-health snapshot** (`plato-bridge.ts:40-45`) — three booleans indicating which backend services are alive. swarm-anchor can store this, but having a single canonical "are my dependencies alive?" call is useful.

### 6.2 What does NOT slot under terax-fleet-modules

- **Time primitives.** No cron, no deadlines, no rate limiters. (→ `t-minus-rs` for these.)
- **Causal ordering / scheduling.** Nothing in terax-fleet-modules tells you *when* to do anything. (→ `tick-engine` / `t-minus-rs::schedule`.)
- **Persistent agent identity / fleet membership.** The "room" string in `queryTiles(room)` is a *topic*, not an *agent*. (→ swarm-anchor's registry.)

### 6.3 What could slot directly under swarm-anchor

The most useful exports for a Python tool combining swarm-anchor + tminus + this repo:

| terax-fleet-modules export | swarm-anchor use case |
|---|---|
| `MAP` (the routing table, `casting-call.ts:4-15`) | Store as a swarm-anchor-shared config so all agents agree on model routing. **Currently not exported — wrapper needs to copy or upstream needs to export it.** |
| `selectModel(CastingRequest) → CastingResult` (`casting-call.ts:17-19`) | Pure function (well, returns `Promise` but has no async work). Easy Python port: a `dict[task, (provider, model, confidence, rationale)]` lookup. |
| `formatTilesAsContext(PlatoTile[]) → str` (`context-fetcher.ts:17-20`) | Pure, sync, stateless. Trivial Python port — `"\n".join(f"- Q: {t.question}\n  A: {t.answer}" for t in tiles)`. |
| `fetchFleetContext(room) → FleetContext` (`context-fetcher.ts:8-15`) | Wrap in `httpx.AsyncClient` + `asyncio.gather(return_exceptions=True)` (the Pythonic equivalent of `Promise.allSettled`). Service URLs become constructor args. |
| `submitTile(tile) → {tile_id, status}` (`plato-bridge.ts:26-30`) | Agent-to-agent memory writes — write a tile when an agent finishes a subtask so the swarm can find it later. |
| `queryTiles(room) → {tiles, tile_count}` (`plato-bridge.ts:32-34`) | Agent-to-agent memory reads — read tiles from a room before starting a subtask. |
| `useFleetContext(room)` (`hooks/useFleetContext.ts:4-14`) | Irrelevant to swarm-anchor — UI hook, not a coordination primitive. |

### 6.4 APIs worth wrapping in Python form

```python
# Suggested Pythonic surfaces (NOT in this repo — see §6.5)

@dataclass
class PlatoTile:
    domain: str
    question: str
    answer: str
    confidence: float
    source: str | None = None
    tags: list[str] | None = None
    _hash: str | None = None

@dataclass(frozen=True)
class CastingResult:
    provider: str
    model: str
    confidence: float
    rationale: str

# Routing table — copy from casting-call.ts:4-15 (after fixing the typo)
CASTING_MAP: dict[str, CastingResult] = {
    "code_review":         CastingResult("zai",        "glm-5.1",                 0.89, "Reasoning model for code review"),
    "deep_reasoning":      CastingResult("zai",        "glm-5.1",                 0.91, "Best reasoning model"),
    # ... etc
}

def select_model(task: str) -> CastingResult:
    return CASTING_MAP.get(task, CASTING_MAP["code_review"])  # explicit fall-through

def format_tiles_as_context(tiles: list[PlatoTile]) -> str:
    return "\n".join(f"- Q: {t.question}\n  A: {t.answer}" for t in tiles)

async def fetch_fleet_context(room: str, *, plato_url: str = "http://localhost:8847",
                              visual_mesh_url: str = "http://localhost:8400",
                              keeper_url: str = "http://localhost:8900",
                              timeout: float = 5.0) -> FleetContext:
    # httpx.AsyncClient + asyncio.gather(return_exceptions=True)
    ...

async def submit_tile(tile: PlatoTile, *, plato_url: str = "http://localhost:8847") -> dict: ...
async def query_tiles(room: str, *, plato_url: str = "http://localhost:8847") -> dict: ...
async def get_fleet_status(...) -> dict[str, bool]: ...
```

A pure-Python port of the four functions plus the routing table is ~50 LOC. The only non-trivial piece is the HTTP fan-out in `fetchFleetContext` — and that's where `asyncio.gather(return_exceptions=True)` maps cleanly onto `Promise.allSettled`.

### 6.5 Discrepancies / gotchas for the Python wrapper

1. **TypeScript build is currently broken** at `casting-call.ts:4` (typo `CastringResult`). A Python wrapper should either (a) declare its own `CastingResult` and copy the MAP verbatim, or (b) depend on a fixed upstream. Don't `pip install`/`npm install` and assume it builds.
2. **`MAP` is module-private.** Not exported in `index.ts:1-4`. The Python wrapper cannot `import` it; must hardcode (or upstream must export).
3. **`useFleetContext.refresh()` is broken** (`hooks/useFleetContext.ts:13`) — Python wrapper should not bother with this hook anyway, but worth knowing if porting the React layer.
4. **`VisualTile` and `getH1Report` are orphans.** If the Python tool needs visual memory, it'll have to grow a real Visual Mesh client; the existing exports are stubs.
5. **No tests, no CI, no license consistency** — greenfield project; treat the API as **soft-stable**.
6. **`runs/summary.json`** is unrelated to this repo and should be ignored (or removed).
7. **Hardcoded URLs + timeouts** — the wrapper should make these constructor args (suggested signature in §6.4).
8. **`selectModel` is `async` despite doing no async work** (`casting-call.ts:17`). The wrapper should keep it sync — there's no reason to `await` a dict lookup. Future-proofing for a network call that's never been added.
9. **The two unused `CastingRequest` fields** (`granularity`, `depth`, `casting-call.ts:1`) — keep them in the Python dataclass for forward compatibility, but the current `selectModel` ignores them entirely.
10. **Provider/model strings diverge from TOOLS.md** (`TOOLS.md:5-22` lists `ByteDance/Seed-2.0-mini`; this repo uses `Bytedance/Seed-2.0-mini`). The wrapper should preserve the repo's exact spelling (`Bytedance` with second `d`) to match the `deepinfra` API expectations.

### 6.6 Verdict

**Strong, narrow synergy.** terax-fleet-modules complements swarm-anchor by providing a curated model-routing table and a battle-ready context-assembly pipeline. It is **not** a time primitive — its connection to the broader `tminus` ecosystem is *positional* (it sits in front of T-zero to assemble what an agent needs before a countdown starts), not *temporal*. The cleanest integration with swarm-anchor is to expose `select_model`, `format_tiles_as_context`, `submit_tile`, `query_tiles`, and `fetch_fleet_context` as Python functions / async coroutines, with the routing table (`CASTING_MAP`) hardcoded or loaded from a shared swarm-anchor config slot. **Highest-leverage single primitive:** `select_model` + the `CASTING_MAP` — agentic systems without curated routing tables waste money on wrong models; this table is the most operationally valuable artifact in the entire repo. **Lowest-leverage:** `useFleetContext` — pure UI, irrelevant to a Python coordination layer. **Worth fixing before any Python wrapper ships:** the `CastringResult` typo and the `useFleetContext.refresh()` bug, plus the license mismatch and the orphan `runs/summary.json`.

---

## 7. Citation Index (file:line)

- `README.md:1` — package title (`🚢 Fleet Modules`)
- `README.md:3` — one-line description
- `README.md:5-12` — install instructions (copy / npm install / npm link)
- `README.md:14-20` — module exports table (4 rows)
- `README.md:22-23` — runtime dep note (`fetch`, Node 18+)
- `README.md:25-29` — dev section (`npm install`, `typecheck`, `build`)
- `package.json:1-3` — name, version, description
- `package.json:5-7` — scripts (`typecheck`, `build`)
- `package.json:11` — license field (`Apache-2.0` — **mismatch with LICENSE file**)
- `package.json:13-16` — peerDependencies (`react >=18`, `typescript >=4.5`)
- `tsconfig.json:1-10` — TS config (ES2020, strict, react-jsx)
- `LICENSE:1-3` — MIT license header (mismatch with `package.json:11`)
- `install.sh:1-20` — install helper (informational only)
- `uninstall.sh:1-5` — unlink helper
- `.gitignore:1-2` — `node_modules/`, `dist/`
- `index.ts:1-4` — barrel re-export
- `plato-bridge.ts:1` — `PLATO_URL` constant (`http://localhost:8847`)
- `plato-bridge.ts:2` — `VISUAL_MESH_URL` constant (`http://localhost:8400`)
- `plato-bridge.ts:3-10` — `PlatoTile` interface
- `plato-bridge.ts:12-19` — `VisualTile` interface (orphan-ish)
- `plato-bridge.ts:21-24` — `fetchJson` helper (5 s timeout, throws on non-2xx)
- `plato-bridge.ts:26-30` — `submitTile` (POST `${PLATO_URL}/submit`)
- `plato-bridge.ts:32-34` — `queryTiles` (GET `${PLATO_URL}/room/${room}`)
- `plato-bridge.ts:36-38` — `getH1Report` (GET `${VISUAL_MESH_URL}/visual/H1`, returns `any`)
- `plato-bridge.ts:40-45` — `getFleetStatus` (parallel health, 1.5 s timeout each)
- `plato-bridge.ts:44` — Keeper URL inline (`http://localhost:8900/status`)
- `casting-call.ts:1` — `CastingRequest` interface
- `casting-call.ts:2` — `CastingResult` interface
- `casting-call.ts:4` — **bug**: `MAP: Record<string, CastringResult>` (typo, should be `CastingResult`)
- `casting-call.ts:4-15` — `MAP` routing table (10 entries; module-private)
- `casting-call.ts:6-15` — each MAP entry (provider, model, confidence, rationale)
- `casting-call.ts:17-19` — `selectModel` (sync-pretending-to-be-async, silent fall-through to `code_review`)
- `context-fetcher.ts:1` — imports (note: `VisualTile` is **unused** in this file's body)
- `context-fetcher.ts:3-6` — `FleetContext` interface
- `context-fetcher.ts:8-15` — `fetchFleetContext` (`Promise.allSettled`, graceful degradation)
- `context-fetcher.ts:17-20` — `formatTilesAsContext` (pure formatter, returns `''` on empty)
- `hooks/useFleetContext.ts:2` — imports `useState`, `useEffect`, `fetchFleetContext`, `FleetContext`
- `hooks/useFleetContext.ts:4-14` — `useFleetContext` hook
- `hooks/useFleetContext.ts:13` — **bug**: `refresh` only sets loading flag, does not re-fetch
- `runs/summary.json:1-13` — **orphan**: MemEye test run artifact, unrelated to this repo

---

## Appendix A — Relationship to sibling tminus repos

This is **the only TypeScript repo** in `/tmp/superinstance-tminus/` (the rest are Rust crates). Its role is the **client/UI bridge layer** of the SuperInstance fleet:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Terax ADE (browser / Node 18+)                │
│                                                                  │
│   ┌──────────────────────┐    ┌────────────────────────────┐    │
│   │  terax-fleet-modules │───▶│  PLATO (8847) — Q&A memory │    │
│   │  (this repo, TS)     │    │  Visual Mesh (8400) — img  │    │
│   │                      │    │  Keeper (8900) — heartbeat │    │
│   └──────────┬───────────┘    └────────────────────────────┘    │
│              │                                                   │
│              │  consumes routing table & context                 │
│              ▼                                                   │
│   ┌──────────────────────┐                                       │
│   │ swarm-anchor         │  (Python, target substrate)           │
│   │ (registry / blackbd) │                                       │
│   └──────────┬───────────┘                                       │
│              │                                                   │
│              │  agent loop calls temporal primitives              │
│              ▼                                                   │
│   ┌──────────────────────┐                                       │
│   │ t-minus-rs (Rust)    │  cron, deadline cascade, rate-limit   │
│   └──────────────────────┘                                       │
└─────────────────────────────────────────────────────────────────┘
```

The Terax ADE uses **terax-fleet-modules** to (1) ask the fleet what it knows, (2) format that into a prompt, (3) pick a model. The ADE then invokes swarm-anchor agents (Python) that use **t-minus-rs** for time-shaped concerns. **terax-fleet-modules is the *spatial/contextual* layer; t-minus-rs is the *temporal* layer; swarm-anchor is the *coordination* layer.** The "T-minus pattern" in terax-fleet-modules is therefore best described as **"context priming at T-minus-zero"** — the act of assembling the prompt *before* a countdown-stamped task begins.