---
applyTo: ".claude/agents/**,.claude/prompts/**,.claude/skills/**,.sdlc/**,scripts/sdlc/**"
---

# Agent collaboration protocol

- The orchestrator is the only agent that talks to the human and the only one that writes `.sdlc/state.md` and the retry ledger (`.sdlc/retry-ledger.json`, rendered to `.sdlc/retry-log.md`).
- Subagents receive a self-contained brief and return a structured report: `files changed`, `summary`, `OPEN QUESTIONS` (if any), `risks`. They never assume prior conversation.
- `OPEN QUESTIONS` format: numbered, each with a suggested default. A subagent with blocking questions writes nothing and returns only the questions. Open questions are not failures and do not use up a retry attempt.
- Ownership: each artifact has exactly one owning agent (see the artifact table in `README.md` and `docs/sdlc/orchestrator.md`). Others report problems; they do not edit it. The `code-reviewer` never edits source or tests.
- Revision requests quote the finding ID or human instruction, and the owner records the change in its revision history.
- Skills: an agent applies the skills named in its prompt and in the orchestrator brief (`.claude/skills/<name>/SKILL.md`). Cite the checklist item or principle behind a finding or decision.

## Retries and revisions (orchestrator-enforced)
- Every stage gets at most 2 attempts (1 initial + 1 retry) for **technical** failures: agent error, invalid or missing output, failed validation.
- On the retry the brief contains `FAILURE CONTEXT` (stage, attempt, exact reason, validation messages, trimmed error output without secrets, what was valid). The agent corrects only the listed problems, does not redo work that already passed, and does not repeat external side effects.
- A second failure stops the workflow with status `BLOCKED` and the exact reason; dependent stages never run.
- A human **Request changes** is a controlled revision, not a failure. The brief contains `REVISION FEEDBACK`; the owner revises; the same gate is shown again. Revisions do not consume retry attempts.
- Bounded loops that are not retries: 3 rounds for clarification and gate-revision check-ins, 2 for review/fix and verification/fix cycles. After the bound, escalate to the human.

## Side effects
- Commits, pushes, PR creation and PR comments are idempotent: check the ledger (`effect-check`) and the real state (`git ls-remote`, `gh pr list --head <branch>`, existing comments) before acting, and record success (`effect-done`). A retry never repeats a completed side effect.
- Never merge a PR, force-push, or push to `main`/`master`.

## Format
- Gate format and approval semantics are defined in `sdlc-orchestrator.agent.md`. Silence is never approval.
- When editing an agent/prompt file, keep frontmatter valid (`name`, `description`, `tools`) and keep the agent's scope narrow. Do not add frontmatter properties the platform does not support.
