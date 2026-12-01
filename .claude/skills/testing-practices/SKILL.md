---
name: testing-practices
description: Test design and automation guidelines — positive/negative, boundary-value analysis, equivalence partitioning, edge cases, regression, isolation, meaningful assertions, test data, plus Selenium (Page Object Model, explicit waits, locators, driver lifecycle) and API testing guidelines (methods, status codes, schemas, auth, error responses) as engineering guidance only. Use when writing or reviewing tests.
---

# Testing practices

Used by `implementer` (tests for its tasks), `verifier` (gap tests) and `code-reviewer` (test review). The project's own runner is `node --test` with `jsdom` (`npm test`). Do **not** add Selenium or REST Assured to this app; sections 6 and 7 are guidelines for when a project has a browser or HTTP API under test.

## 1. Test design techniques
- **Equivalence partitioning:** split each input into classes that should behave the same and test one value per class. Title: valid text, empty, whitespace-only, invisible-only, over-long, non-string.
- **Boundary-value analysis:** test on and either side of every limit. Limit 100 code points: 0, 1, 99, 100, 101; emoji counted as one code point.
- **Positive / negative:** each requirement has at least one passing and one rejecting case with the expected code or message.
- **Edge cases:** Unicode, leading/trailing spaces, markup in text (rendered inert), rapid repeated submit, two tabs, storage blocked/full/corrupt, very large list (500).
- **Regression:** a fixed defect gets a test that fails on the old code (name it after the finding ID, e.g. `cr7_...`). Never delete or weaken an existing test to get green.

## 2. Structure and isolation
- Arrange / Act / Assert, one behaviour per test; name tests by requirement and behaviour: `fr4_blank_title_is_rejected`.
- Hermetic: no network, no real clock/randomness without control, no shared mutable state between tests; fresh fake storage per test; no order dependence; passes when run alone and in any order; repeatable on every run.
- Test at the lowest level that proves the behaviour (unit), then a few integration tests on the real page in jsdom, then a real-browser smoke script.

## 3. Meaningful assertions
- Assert the observable outcome (value, DOM text, stored JSON, code), not just "does not throw".
- Assert negatives too: the invalid input did **not** reach storage; the secret **did not** appear in output.
- Use `assert.deepEqual` on whole results for shape; avoid assertions that pass on empty data (`length >= 0`).

## 4. Test data management
- Fixtures live in `tests/fixtures/`, one file per case, with a descriptive name (`duplicate-ids.json`). Fake values only (`ghp_FAKE...`, `example.com`).
- Build data with small helpers rather than copy-pasting large literals; keep fixtures minimal and commented by name, not by prose.
- No real credentials, personal data or production exports.

## 5. Reporting
Report the exact command, counts (pass/fail/skipped), duration and any not-run items as `Not Found: <why>`. Never paraphrase counts.

## 6. Selenium / browser automation guidelines (guidance only)
- **Page Object Model:** one class per page/component holding locators and actions (`TodoPage.addTask(title)`, `TodoPage.visibleTasks()`); tests contain intent and assertions, not locators.
- **Locators, most to least stable:** dedicated test attributes (`data-testid`) or `id` > accessible name/role/label > stable CSS class > relative CSS. Avoid absolute XPath, index-based paths, text that changes with copy.
- **Waits:** explicit waits on a condition (`WebDriverWait` + `ExpectedConditions`: visible, clickable, text present). No `Thread.sleep()`/fixed sleeps; do not mix implicit and explicit waits.
- **Reusable page methods:** return the next page object or data; no assertions hidden inside page methods except guard conditions.
- **Driver lifecycle:** create the driver per test or per class via a factory/fixture, always `quit()` in teardown (even on failure), configure headless and window size explicitly, no shared driver across parallel tests.
- **Independence:** each test sets up its own state (clear storage/cookies) and does not depend on another test's result.
- **Assertions and synchronization:** assert after the wait for the final state; capture a screenshot and page source on failure.

## 7. API testing guidelines (guidance only)
- **Method validation:** each endpoint called with the allowed method succeeds; disallowed methods return 405 with an `Allow` header; idempotency of GET/PUT/DELETE checked; POST creates once.
- **Status codes:** assert the exact code per scenario (200/201/204 success; 400 validation; 401 unauthenticated; 403 unauthorised; 404 missing; 409 conflict; 422; 429; 5xx never expected on bad input).
- **Request/response validation:** required fields, types, formats, enum values, content type, pagination, and that the response body matches what was stored (read back).
- **Headers and authentication:** missing, invalid and expired credentials rejected; secrets come from environment, never in test code or logs; check `Content-Type`, caching and CORS headers where specified.
- **JSON schema validation:** validate every success and error body against a versioned schema; fail on unexpected extra/missing fields where the contract forbids them.
- **Positive and negative scenarios:** valid payloads, missing fields, wrong types, unknown fields, duplicates, oversize payloads, injection strings.
- **Boundary conditions:** min/max lengths and numbers, empty arrays, first/last page, rate limits.
- **Error responses:** stable error code and message structure, no stack traces or internals, correct status for each error class.

## 8. Checklist
- [ ] Positive, negative, boundary and failure case for each requirement
- [ ] Tests independent, repeatable, no network; assertions specific
- [ ] Regression test added for each fixed defect
- [ ] Fixtures minimal, fake, named by case; no secrets
