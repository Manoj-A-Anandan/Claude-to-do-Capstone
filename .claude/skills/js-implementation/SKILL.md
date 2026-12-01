---
name: js-implementation
description: JavaScript implementation standards for this repository — actual conventions (ES5 IIFE modules with createX factories in src/, CommonJS tests), naming, const/let/var rules, input validation, error handling, DRY, UI/business separation, readability, and when not to refactor. Use in the implementation and remediation stages.
---

# JavaScript implementation

Used by `implementer`. First **read the neighbouring files** and match them; this skill states what the repo already does.

## 1. Conventions in this repository (observed, not assumed)
- `src/*.js` run in the browser from `file://` with no build step. Each file is an IIFE: `(function (global) { 'use strict'; ... global.Todo = global.Todo || {}; global.Todo.createX = createX; })(typeof globalThis !== 'undefined' ? globalThis : this);`
- Modules are **factory functions** `createTaskService(deps)` that receive collaborators (`validator`, `store`) — keep dependency injection.
- Existing `src/` code uses `var` and `function` expressions (ES5 style). **Match it inside existing files**; do not mass-convert to `let/const` or arrow functions (unnecessary refactoring, large diff, regression risk). New files under `src/` follow the same ES5 style unless the architecture changes.
- Tests, scripts and tooling (`tests/`, `scripts/`) are Node CommonJS and use `const`/`let`, `node:test`, `node:assert/strict`.
- Doc comment: one line `/** ... */` above each factory/public function, describing what it does. Comment only the non-obvious *why*.

## 2. Naming
- `camelCase` for variables, functions, parameters, properties: `validateTitle`, `pendingTasks`.
- `PascalCase` for classes/constructors (and namespace objects such as `Todo`). Factories are `createXxx` camelCase.
- `UPPER_SNAKE_CASE` for true constants and status/warning codes: `MAX_CODE_POINTS`, `'SAVE_FAILED'`.
- Booleans read as questions: `isUsable`, `hasVisibleCharacter`. Functions are verbs, data are nouns. No single-letter names except short loop indices; no abbreviations a newcomer cannot decode.
- A file name matches its main export: `task-validator.js` -> `createTaskValidator`.

## 3. Declarations and scope
- `const` by default in modern files, `let` only when reassigned, never `var` in new modern (CommonJS/tooling) files. In ES5 `src/` files use `var` at the top of the smallest enclosing function.
- No new implicit or window-level globals. The only global is the `Todo` namespace written once at the file end. Everything else stays inside the IIFE/factory.
- Declare constants (limits, regexes, codes) once at the top of the module; do not repeat literals.
- Use `===`; no `eval`, `with`, `document.write`.

## 4. Functions
- Small (aim under ~25 lines), one responsibility, few parameters (more than 3 means pass an options object). Return values, avoid mutating arguments; copy arrays/objects you hand out.
- Pure logic (validation, id assignment, merging) is separate from side effects (storage, DOM).
- No duplicated logic: if the same rule appears twice, extract one function and call it from both places. Extract only when there are two real uses.

## 5. Input validation and error handling
- Validate at the boundary (user input, stored data, parsed JSON, function arguments from outside the module): type, shape, range, length. Normalise (trim) once.
- Expected failures return a result object `{ ok: false, code: 'EMPTY' }`; do not throw for bad user input. Programmer errors may throw.
- Every `try/catch` handles a specific, known failure (storage access, `JSON.parse`) and does something meaningful; no empty `catch`. User messages are plain and non-technical; no stack traces, tokens or internals.
- Treat stored and external data as untrusted: check it is an array of records with finite integer ids, string titles, boolean flags, unique ids.
- Render untrusted text with `textContent`, never `innerHTML`.

## 6. UI vs business logic
- `task-view.js` only reads/writes the DOM; `task-service.js`/`task-validator.js`/`task-store.js` never touch `document`. `app.js` only wires events to service calls and results to view calls.
- Messages and codes: service returns codes; the view maps codes to text.

## 7. Scope discipline
- Implement only the assigned task. Do not rename, reformat or restructure code you were not asked to change; do not add features, options or abstractions "for later".
- Fixing a finding: change the minimum needed, add a test that fails before the fix and passes after.
- New dependency: only with name, version and reason in your report; prefer none.

## 8. Self-check before reporting
- [ ] Names follow section 2; no new globals; `const/let/var` match the file's style
- [ ] Inputs validated at the boundary; every error path has a defined result and a test
- [ ] No duplicated logic; no dead code or debug output; no secrets
- [ ] UI code has no business rules; business code has no DOM
- [ ] `npm test` passes and a test covers each new branch (positive, negative, boundary)
