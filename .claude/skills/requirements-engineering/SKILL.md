---
name: requirements-engineering
description: Engineering checklist for turning a user story into testable requirements — completeness/consistency checks, FR vs NFR, ambiguity and contradiction detection, feasibility, testability, Given/When/Then with positive/negative/boundary cases, edge cases, traceability and clarification handling. Use in the requirements stage and when validating docs/requirements.md.
---

# Requirements engineering

Used by `requirements-analyst` (author) and by the orchestrator when validating stage W2. Output template stays in `requirements-analyst.agent.md`.

## 1. Decompose the story
- Extract: actor, goal, trigger, inputs, outputs, data stored, constraints, platforms, explicit out-of-scope.
- One requirement = one verifiable behaviour. Split on "and", "or", "also", "etc.". `FR-4: validate and save the title` becomes two requirements.
- **Functional (FR)** says what the system does in response to what. **Non-functional (NFR)** says how well, with a measurable target. Cover these NFR categories or state why one is irrelevant: security, reliability/error handling, usability/accessibility, performance/scale, portability/browsers, maintainability/testability.

## 2. Ambiguity and contradiction detection
| Smell | Example | Fix |
|-------|---------|-----|
| Vague quantifier | "fast", "large list", "friendly" | Number + unit + condition ("renders 500 tasks in under 200 ms") |
| Undefined term | "task title" length, "empty" | Define: trimmed? Unicode code points or UTF-16 units? invisible characters? |
| Hidden OR | "Enter or click saves" | Two acceptance criteria |
| Passive/no actor | "The task is saved" | Who saves, when, where |
| Unbounded list | "such as", "etc." | Closed list or an explicit rule |
| Contradiction | FR says "duplicates allowed", NFR says "titles unique" | List both IDs, stop, ask |

Contradiction check: compare every pair of FRs that touch the same data, and every NFR with the FRs it constrains. A contradiction is never resolved silently; it goes to `OPEN QUESTIONS` with both IDs quoted.

## 3. Feasibility and testability
- Feasible: is it achievable in the chosen platform with no new dependency (e.g., browser local storage is per-origin, about 5 MB, can be blocked or full)? Flag platform limits as constraints, not as wishes.
- Testable: you can name the input, the action and an observable result. If the result is only "works well", rewrite it. If it needs a human (screen reader announcement), say so and mark it a manual check.

## 4. Acceptance criteria (Given / When / Then)
Write each criterion so it maps to one automated test:
```
Given the list is empty and the input is focused
When the user types "  Buy milk  " and presses Enter
Then a task "Buy milk" (trimmed) appears as incomplete, the input is cleared and focused
```
For every FR give at least: **one positive**, **one negative**, **one boundary** scenario.
- Boundary: length 0, 1, max, max+1 (100 / 101 code points); first item, 500th item; storage empty vs full.
- Negative: empty, whitespace-only, invisible-only, wrong type, malformed saved data, storage unavailable.
- Edge cases to consider by default: Unicode (emoji, combining marks, RTL), leading/trailing spaces, rapid double submit, two tabs, refresh mid-action, offline/blocked storage, very long input, special characters and markup in text (must be inert), keyboard-only use.

## 5. Traceability
- Stable IDs (`FR-n`, `NFR-n`, never renumbered). Each requirement lists the story sentence it came from, or is marked `Added by analyst: <reason>`.
- Every FR/NFR must be coverable downstream: component (architecture §12), task (impl-plan §7), test (traceability.md). Write criteria so that this is possible.

## 6. Missing information and clarification
- If an unanswered question would change design or tests, it is blocking: return only `OPEN QUESTIONS` (numbered, each with a suggested default, max ~10, grouped).
- Non-blocking gaps become **Assumptions** (with the default chosen) and **Open Items**; never guess silently.
- When answers arrive, log them in the Clarification Log and bump the version; do not renumber.

## 7. Validation checklist (used for stage W2 validation)
- [ ] Every FR has Priority and at least one Given/When/Then; positive + negative + boundary present
- [ ] Every NFR has a measurable target
- [ ] No vague words without a number; no contradictions between IDs
- [ ] Scope has In and Out lists; Assumptions and Open Items present (or "none")
- [ ] Sections 1-9 of the template exist; IDs are unique
