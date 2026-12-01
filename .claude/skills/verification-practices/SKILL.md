---
name: verification-practices
description: Independent verification procedure — run tests yourself, validate against acceptance criteria, requirement-to-test traceability, regression validation, documentation consistency, evidence capture and an explicit PASS/FAIL/BLOCKED verdict. Use in the verification stage.
---

# Verification practices

Used by `verifier`. Verification is **independent**: do not trust the implementer's or reviewer's reported results; run everything again in this session. See `testing-practices` for test design.

## 1. Independent execution
- Start from a clean state: `git status`, confirm the branch/commit under test, `npm ci` (or `npm install` if no lockfile) only when dependencies are missing.
- Run the project's real commands: `npm test` (and `npm run test:sdlc` for the workflow tooling when present). Capture the **exact command, exit code, counts and duration**. Run the suite twice if anything looks flaky; a test that passes only sometimes is a FAIL, not a pass.
- If a tool is missing (browser, runtime), the item is `BLOCKED` with `Not Found: <tool>`; never mark it PASS.

## 2. Acceptance-criteria validation
- Take each Given/When/Then from `docs/requirements.md`. For each, find the automated test that exercises it (positive, negative, boundary) and confirm it asserts the *Then*.
- Missing test: add one under `tests/` (tests and fixtures only; never production code). A defect goes in the report with severity, repro and suggested owner.

## 3. Requirement-to-test traceability
- Produce a table `Requirement -> Test file::test name -> Result`. Every FR/NFR has a row; a requirement with no test is `FAIL` (or `Not Found: manual check` when only a human can verify, listed in Not Verified).
- Cross-check against `docs/traceability.md`; mismatches are documentation defects to report.

## 4. Regression validation
- Whole suite, not only new tests. Compare counts with the previous verification report; a drop in test count without an explained removal is a defect.
- Confirm each previously fixed finding (`CR-n`, `D-n`) still has its regression test and it passes.
- Optional hand mutation: change a rule (limit, comparison, validation) in a scratch copy or temporarily and confirm a test fails; restore immediately and show the diff is clean.

## 5. Documentation consistency
- Use the `docs-sync-check` skill: README commands run as written, counts quoted in docs match real output, links resolve, IDs exist, CHANGELOG matches behaviour.
- Check workflow docs: every stage in `docs/sdlc/orchestrator.md` exists in `sdlc-orchestrator.agent.md`; every referenced skill/instruction file exists.

## 6. Evidence
- Paste raw output (trimmed, no secrets, no absolute local paths) into `docs/verification-report.md`. Record date, commit hash, commands, counts, and anything not run.
- Evidence must come from this session; reuse of old output is not evidence.

## 7. Verdict — exactly one
| Status | When |
|--------|------|
| **PASS** | All commands ran, all tests pass, every Must acceptance criterion has a passing test, docs consistent |
| **FAIL** | Any test fails, a Must criterion lacks a test, a regression, or a documentation claim is false |
| **BLOCKED** | Verification could not be completed (missing tool/environment/access); say what and why |
A FAIL or BLOCKED verdict is returned with the failing items; it is never softened to "PASS with notes".
