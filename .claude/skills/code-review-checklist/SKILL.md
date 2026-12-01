---
name: code-review-checklist
description: Practical 15-point code review checklist (correctness, requirements, JS naming, SOLID, DRY/KISS, patterns, readability, duplication, error handling, input validation, security, performance, regression risk, test coverage, dependency/config safety) with Blocker/Major/Minor/Suggestion severities and mandatory file:line evidence. Use in the code review and re-review stages.
---

# Code review checklist

Used by `code-reviewer`. The reviewer **reports; it never modifies production code or tests**. Findings go to the orchestrator, which delegates remediation to `implementer` and then asks for a re-review.

## Severity (use exactly these four)
| Severity | Meaning | Effect |
|----------|---------|--------|
| **Blocker** | Wrong or unsafe behaviour; a Must requirement fails; security hole; data loss; broken build/tests | Must be fixed; remediation loop starts |
| **Major** | Likely bug, missing required test, missing validation/error handling, clear violation of the architecture | Must be fixed (or accepted by the human) before verification |
| **Minor** | Maintainability or clarity problem with limited risk (naming, small duplication, weak assertion) | Fix if cheap; may be deferred and listed in PR Known Limitations |
| **Suggestion** | Optional improvement; no defect | No action required |
Mapping for older reports: `High` = Major; `Medium`/`Low` = Minor.

## Evidence rule
Every finding has: ID (`CR-n`), severity, checklist area, **`path:line`** (or `path:start-end`), what is wrong (quote the code or behaviour), why it matters (impact), and a concrete recommendation. No file and line = not a finding. No opinions already enforced by a linter unless the linter fails. If a lens has nothing, write "no issues found" — never invent findings.

## The 15 checks
For each, record `Pass`, `Pass with notes` or `Fail` with evidence.

1. **Functional correctness** — Trace each FR through the code. Check off-by-one, boundary values (0/1/max/max+1), null/undefined, async ordering, state after failure. Run the tests; run the code path you doubt.
2. **Requirement compliance** — Every FR/NFR has code and a test (build the Requirement -> Code -> Test table). Behaviour not in any requirement (gold-plating) is a Minor unless risky. Deviations from `docs/architecture.md` are Major unless documented.
3. **JavaScript naming conventions** — camelCase variables/functions, PascalCase classes, UPPER_SNAKE constants/codes, boolean names as questions, file name matches export; match the file's existing style (ES5 `var` in `src/`). See `js-implementation`.
4. **SOLID where applicable** — Single responsibility (a function that validates, saves and renders is Major); dependencies injected not constructed; consumers depend on small interfaces; extension by data/table rather than editing many branches. Do not demand SOLID ceremony in a 10-line helper.
5. **DRY and KISS** — Same rule or literal in two places; abstraction with a single user; config nobody sets; indirection that hides a 3-line operation.
6. **Design patterns** — Pattern used matches the problem (factory/adapter/observer/result object) and the architecture; flag both misuse and a missing pattern only when it causes a concrete defect.
7. **Readability and maintainability** — Function length (>~25 lines needs a reason), nesting depth (>3), unclear names, dead code, commented-out code, stale comments, magic numbers.
8. **Duplicate code** — Identical or near-identical blocks across `src/` and tests; propose the shared function and name both locations.
9. **Error and exception handling** — No empty `catch`; every external boundary (storage, JSON.parse, DOM lookup) has a defined failure result; expected failures are values, not thrown; messages are user-safe; no swallowed rejections.
10. **Input validation** — Validated at the boundary (type, shape, range, length, trimming); stored/external data treated as untrusted; limits enforced in one place.
11. **Security** — Untrusted text reaches the DOM only via `textContent`; no `innerHTML`/`eval`/`Function`/`document.write`/inline handlers built from data; no secrets, tokens or absolute local paths in code, fixtures, logs or output; no shell/query string concatenation; path traversal; prototype pollution via `Object.assign`/merge on parsed JSON; unsafe `target=_blank`.
12. **Performance** — Needless O(n^2), re-rendering the whole list per keystroke, synchronous storage in a loop, unbounded growth, listeners added repeatedly without removal. Flag only with a stated scale (e.g., 500 tasks) and impact.
13. **Regression risk** — What existing behaviour does this diff touch? Are existing tests still meaningful (not weakened, skipped, or deleted)? Public function signatures or stored-data format changed without migration?
14. **Test coverage** — Positive, negative, boundary and failure tests for every changed branch; assertions are specific (value, not just "no throw"); tests are isolated and deterministic; a secret-leak test exists where relevant. Run `npm test` and report counts; coverage if available else `Not Found`.
15. **Dependency and configuration safety** — Run `npm audit` (report counts or `Not Found: npm`); lockfile present and in sync; versions pinned; no unnecessary packages; no real values in config; `.gitignore` covers env files.

## Process
1. Read requirements, architecture, impl-plan, then the diff (`git diff <base>...HEAD`) and whole touched files.
2. Run the existing tests and read-only checks. Do not install tools.
3. Fill the 15-row result table, then the findings table, then the trace table, then verdict (`Approve` | `Approve with notes` | `Changes required`). Any open Blocker or Major means `Changes required`.
4. Report to the orchestrator: verdict, counts per severity, IDs of Blocker/Major findings. Do **not** edit source files or tests, even for a one-line fix.
5. Re-review: re-check each previously reported ID against the new diff; set `Fixed`, `Open` or `Won't fix (reason)`; look for regressions introduced by the fixes; keep the history.

## Output additions to `docs/code-review.md`
Use the 15 check names as the Checklist Result rows. The Findings table `Severity` column uses only the four labels above.
