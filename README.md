# Afrowave Project Template

A reusable **agent-ready starter repository** for new Afrowave projects. Use GitHub's **Use this template → Create a new repository** action. This repository provides a small, predictable project structure; shared AI standards live separately at **[Afrowave AISettings](https://github.com/afrowaveltd/AISettings)**.

## Quick start
1. Click **Use this template → Create a new repository** (not Fork).
2. Choose a project name, visibility and owner. The new repository starts with its own main branch and a copy of these starter files.
3. Edit this README with the new project's identity and purpose; fill in `Docs/ImplementationPlan.md` and select a license (see `LICENSE-CHOICE.md`).
4. Read `AGENTS.md` and `Docs/DevelopmentHandoff.md`. Assign a bounded task using a GitHub issue; the worker should check current origin/main and open PRs before coding.
5. The agent works in a dedicated short-lived branch/worktree, runs tests, commits/pushes verified slices and opens a PR **against main**. Merge only after required checks and review.
6. Keep `Docs/ImplementationStatus.md` and the handoff current. Main remains the integration source of truth.

## Included files
| File | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Essential local agent instructions and links to canonical shared standards |
| [Docs/ImplementationPlan.md](Docs/ImplementationPlan.md) | Project goals, milestones and acceptance criteria |
| [Docs/ImplementationStatus.md](Docs/ImplementationStatus.md) | Verified progress and current main state |
| [Docs/DevelopmentHandoff.md](Docs/DevelopmentHandoff.md) | Cross-agent checkpoint and recovery |
| [Docs/Ideas.md](Docs/Ideas.md) | Unapproved ideas kept separate from implementation |
| [.github/pull_request_template.md](.github/pull_request_template.md) | Standard PR evidence and review checklist |
| [.github/ISSUE_TEMPLATE/agent-task.md](.github/ISSUE_TEMPLATE/agent-task.md) | Repeatable agent task intake |
| [.gitignore](.gitignore) | Minimal general exclusions |
| [LICENSE-CHOICE.md](LICENSE-CHOICE.md) | Reminder to choose a project license |

## Canonical shared instructions
- [Common Agent Charter](https://github.com/afrowaveltd/AISettings/blob/main/standards/COMMON-AGENT-CHARTER.md)
- [Main-first Git Workflow](https://github.com/afrowaveltd/AISettings/blob/main/standards/GIT-WORKFLOW.md)
- [Agent Lab and External Orchestration roadmap](https://github.com/afrowaveltd/AISettings/blob/main/standards/AGENT-LAB-ROADMAP.md)
- [Reusable task prompts and handoffs](https://github.com/afrowaveltd/AISettings/tree/main/templates)

**Important:** Template files are copied only when the new repository is created; future template updates do not automatically propagate. A remote URL is not automatically read by every agent, so essential startup instructions are kept locally in `AGENTS.md`. Project-specific instructions and explicit owner decisions remain in force. Do not claim CI exists until configured for the chosen technology.

## New project information (replace this section)
- **Name:** [PROJECT NAME]
- **Purpose:** [ONE PARAGRAPH]
- **Target users:** [AUDIENCE]
- **Language/toolchain:** [TO DECIDE]
- **License:** [TO DECIDE]
- **Status:** Planning

Afrowave — collaboration, respect and useful tools for people.
