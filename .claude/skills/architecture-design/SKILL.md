---
name: architecture-design
description: Design principles and review lenses for architecture work — separation of concerns, SOLID, DRY/KISS, fitting design patterns, modularity, scalability, error handling and resilience, security, data flow and dependency direction, and avoiding over-engineering. Use in the architecture, design-review and architecture-revision stages.
---

# Architecture and design

Used by `architect` (author), `design-reviewer` (reviewer) and `implementation-planner` (to respect boundaries). Document template stays in `architect.agent.md`.

## 1. Principles, applied concretely
| Principle | What it means here | Smell to flag |
|-----------|--------------------|---------------|
| Separation of concerns | One component = one reason to change: validation, storage, business rules/state, rendering, wiring | A function that reads storage and builds DOM; a validator that knows the DOM |
| Single responsibility | Component description fits one sentence without "and" | "Service validates, saves and renders" |
| Open/closed | New behaviour (a new warning code) is added by extending a table/map, not by editing many `if` chains | Same `switch` on a code in three files |
| Liskov / interface segregation | Anything injected (store, storage, validator) exposes only the few methods callers use; a fake can replace it | Consumers reaching into internals; fakes needing 10 methods |
| Dependency inversion | Business logic receives its collaborators (`createTaskService({ store, validator })`), it does not construct or import them | `new`/global access to storage inside logic |
| DRY | One source of truth for rules (limits, codes, messages) | Max length defined in validator and view |
| KISS / YAGNI | Smallest design that satisfies the FR/NFR; no layer, config or abstraction without a requirement | Plugin system, event bus, framework for a 5-function app |

## 2. Dependency direction and data flow
- Draw dependencies as arrows; they must point one way: `wiring -> view, service -> store, validator`. UI depends on logic, never the reverse. No cycles.
- Draw the happy path and each failure path (invalid input, storage unavailable, corrupt data, concurrent writer) as a sequence. Each step names who owns the data and where validation happens (at the boundary, once).
- State has one owner. Copies handed out are copies (no shared mutable arrays across components).

## 3. Design patterns: use only when a requirement pays for them
| Pattern | Use when | Do not use when |
|---------|----------|-----------------|
| Factory function / module (`createX(deps)`) | Need injectable collaborators and no shared global state | A single stateless helper |
| Adapter | Wrapping an unreliable/foreign API (browser storage) behind a small interface with explicit result statuses | The API is already simple and stable |
| Observer / event | Several consumers react to one change (cross-tab `storage` event) | One caller, one callee |
| Strategy / lookup table | Behaviour varies by code or type and will grow | Two fixed cases |
| Result object (`{ ok, code }`) | Expected failures are part of the flow; callers must handle them | Truly exceptional states (programmer errors) |
State the pattern, the requirement ID that justifies it, and the simpler alternative rejected.

## 4. Error handling and resilience
- Classify: **expected** (bad input, storage blocked/full, corrupt saved data) returns a typed result and a user-visible, non-technical message; **unexpected** (bug) fails loudly in tests, never swallowed with an empty `catch`.
- Every external boundary (storage, network, file, parse) has: failure behaviour, timeout/limit, what the user sees, what is logged (no secrets).
- Degrade rather than crash: keep working in memory if persistence fails, and say so. Back up data before destructive overwrite. Retry only idempotent operations, bounded, with backoff.
- Concurrency: define the strategy (read-modify-write, last-writer-wins, versioning) and its known race window.

## 5. Security
- Validate at the trust boundary; encode at the output sink. Untrusted text goes to the DOM via `textContent`, never `innerHTML`/`eval`/`document.write`.
- No secrets in code, config, logs, fixtures or output; config via environment/args. Least privilege for tokens and file access; restrict paths to the workspace.
- Parse stored/external data defensively (type, shape, range, unique ids) and treat it as untrusted.
- Minimise dependencies; pin versions; justify each in the architecture's technology table.

## 6. Scalability and maintainability
- State the scale assumption with a number (e.g., 500 tasks), where it breaks (O(n) re-render, storage quota), and the first fix, without building the fix now.
- Names in code equal component names in the architecture. Each component is testable alone through its injected seams.
- Document decisions with options considered (at least two), the choice, and the requirement IDs driving it.

## 7. Avoiding over-engineering
Ask for each box in the diagram: which FR/NFR needs it? If none, remove it. Ask for each option/config flag: who sets it? If nobody, remove it. Prefer the standard library and platform features.

## 8. Validation checklist (stages W4 / W5 / W6)
- [ ] Every FR/NFR maps to a component (§12); no component without a requirement
- [ ] Dependency arrows are acyclic and UI-to-logic only; each component has one responsibility sentence
- [ ] Failure flows drawn for each external boundary; security section names input, output and secret handling
- [ ] Each pattern/technology choice cites a requirement and a rejected alternative
- [ ] Revision history row exists for each version; every review finding ID addressed or explained
