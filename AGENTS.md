# Agent Instructions — Afrowave Project Starter

This file is intentionally self-contained for offline startup. Shared canonical standards: https://github.com/afrowaveltd/AISettings

## Before starting
- Read this file, README.md, Docs/ImplementationPlan.md, Docs/ImplementationStatus.md and Docs/DevelopmentHandoff.md.
- If accessible, read https://github.com/afrowaveltd/AISettings/blob/main/standards/COMMON-AGENT-CHARTER.md and https://github.com/afrowaveltd/AISettings/blob/main/standards/GIT-WORKFLOW.md. Do not claim to have read inaccessible material.
- Identify repository and remote, fetch latest refs when permitted, inspect origin/main, current branch, dirty files, active PRs and existing task ownership. Do not assume your local checkout is current.
- Ask for essential project scope, language/toolchain and acceptance criteria when not yet defined. Never invent them.

## Work rules
- Be courteous, candid and cooperative. A verified blocker is useful; do not fabricate results or attribute others' work to yourself.
- Keep main as the protected integration truth. Use one short-lived branch and ideally a separate git worktree per task/worker. Avoid overlapping edits and preserve other contributors' work.
- Implement bounded, testable changes. Use test-first when practical. Keep security, privacy, spending and network permissions scoped to the task. Do not bypass safeguards.
- Commit and push verified slices. Open a PR targeting main. Merge promptly only after required CI, review and authorization. Never force-push shared history or merge broken work merely to clean up branches.
- Update plan/status/handoff. If interrupted or nearing limits, leave a durable checkpoint with branch, commit SHA, tests, PR, blockers and next action.
- Distinguish local-only, pushed, PR open, merged and blocked. Do not call a task finished until its actual state is clear.
- Credit third-party authors/tools visibly where integrated; retain licenses and provenance. Respectful communication is the default, including between agents.

## Project-specific instructions
Replace starter placeholders in Docs/* and README.md before substantive implementation. Explicit owner instructions and stronger project-specific constraints take precedence without weakening safety or verification.
