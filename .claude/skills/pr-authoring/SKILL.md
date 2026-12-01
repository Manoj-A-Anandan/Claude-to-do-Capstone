---
name: pr-authoring
description: Rules and checklist for writing the PR title, the five required PR sections (Summary, Changes Made, Test Evidence, Known Limitations, Reviewer Checklist) and the changelog entry. Use in the PR stage.
---

# PR authoring

## Title
Conventional Commit style, under 70 characters: `feat: sync docs from repository metadata`.

## AI disclosure (mandatory in every PR body)
Placed directly under the title and above `## Summary`, in the actual PR body (`docs/pr-description.md` is used as `--body-file`). Copy it word for word; do not shorten, reword or move it:

```markdown
## 🤖 AI-Assisted Pull Request

This pull request was created with the assistance of an AI-driven SDLC workflow.

AI assistance was used for requirements analysis, planning, design, implementation and supporting documentation, as applicable to this PR.

**Human Review Required:**
All generated changes and supporting evidence must be reviewed and validated by a human before approval and merging.
```

`node scripts/sdlc/check-pr-body.js docs/pr-description.md` enforces this (exit 0 required before drafting is complete and again before `gh pr create`).

Optional PR comment: a short pointer to the disclosure that starts with the marker `<!-- ai-sdlc-disclosure -->`. Before posting, list the PR's comments and skip if the marker already exists, so retries never duplicate it.

## Required sections (all five, in this order, after the disclosure)
1. **Summary** — 2-3 sentences: what was built, why, link to the story.
2. **Changes Made** — bullets `path — added|modified — reason (T-xx, FR-x)`. Every file in `git diff --stat` appears.
3. **Test Evidence** — real command lines and output (pass/fail counts, coverage) from `docs/verification-report.md`, or a CI link. Never paraphrase failures away.
4. **Known Limitations** — `Not Found` items, out-of-scope, deferred findings (DR-/CR- ids), accepted risks, unverified areas.
5. **Reviewer Checklist** — tick-list the reviewer completes before approving (requirements met, architecture matches, no secrets, error handling, tests incl. edge cases, dependencies, docs in sync, limitations acceptable).

## Changelog entry
Keep a Changelog groups: Added, Changed, Fixed, Security. User-visible behaviour only, one line each, past tense not required but be consistent.

## Pre-publish gate
- Working tree contains only intended files; no secrets (`git diff` scan for token-like strings).
- Docs-sync `final-scope` reported in sync.
- AI disclosure present and `check-pr-body.js` exits 0.
- Show the push and `gh pr create` commands to the human before executing. Never force-push, push to main/master, or merge.
- External actions are idempotent: check the retry ledger (`effect-check`) and GitHub (`gh pr list --head <branch>`, existing comments) before pushing, creating or commenting. Report PR created / annotated / commented only after verifying it with `gh`.
