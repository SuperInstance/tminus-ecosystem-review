# T-Minus System Documentation Brief

You are documenting one specific repo in the SuperInstance tminus ecosystem. Your job is **thorough** exploration — this documentation will drive the design of a new Python tool that combines the tminus capabilities with swarm-anchor.

## What to document

For your assigned repo, produce a single markdown file saved as `<repo>-DOCS.md` in `/tmp/superinstance-tminus/`. It must include:

### 1. Purpose & Architecture (200-400 words)
- One-paragraph description of what this repo does
- The core problem it solves
- Where it fits in the broader SuperInstance ecosystem (related repos)

### 2. Public API surface
- All public types / structs / classes
- All public functions / methods  
- All public traits / protocols
- For each: signature + 1-line purpose comment

### 3. Key data structures (full definition, with comments explaining purpose)
- Events
- Countdowns / timers / deadlines  
- Subscriptions / registry
- Whatever the core vocabulary is

### 4. Integration points
- What this repo consumes (deps, other tminus repos, fleet ecosystem)
- What consumes this repo (likely users)
- CLI surface if any
- Wire formats / messages if any

### 5. Tests & behaviors
- How many tests
- What's covered (categories)
- Notable behaviors (rate limits, error modes, edge cases)

### 6. The "synergy with swarm-anchor" verdict
- Does it cover things swarm-anchor doesn't? List them.
- Could this slot directly under swarm-anchor? Note which exports would be useful
- Any APIs that should be wrapped/exposed in Python form?

### 7. Cite everywhere
- File:line citations for every claim
- Title bar at top with reviewer name, date, repo scope

## Output format

```markdown
# <Repo Name> — Architecture Notes

> Reviewer: <model-name>  
> Date: 2026-07-15  
> Scope: /tmp/superinstance-tminus/<repo-name>/  
> Goal: Document for synergy with swarm-anchor (Python multi-agent shared state)

## 1. Purpose & Architecture
...

## 2. Public API Surface
...

(etc.)
```

## Method

1. `ls` the repo, `cat` README, walk Cargo.toml/package.json
2. Read top-level src/lib.rs or package index
3. Read key files — governance, scheduler, event, time-core, etc.
4. Document everything you find
5. Cite file:line throughout
6. Don't make things up — if you don't know, say so

Output to `/tmp/superinstance-tminus/<repo>-DOCS.md`. Be heavy with detail — this is for design.
