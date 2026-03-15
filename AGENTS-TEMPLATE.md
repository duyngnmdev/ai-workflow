# AGENTS.md — Superpowers Workflow

> Copy this file to your project root as `AGENTS.md`. Customize the overrides section for your project.

## Pipeline Overview

**Superpowers workflow:** brainstorming → writing-plans → subagent-driven-development (or executing-plans) → finishing-a-development-branch

## Installation

Install Superpowers plugin in Cursor Agent chat:

```
/plugin-add superpowers
```

## Commands (Superpowers Skills)

| Command | Skill | When to Use |
|---------|-------|-------------|
| `/brainstorm` | superpowers:brainstorming | Before any creative work; design exploration |
| `/write-plan` | superpowers:writing-plans | After design approved; create implementation plan |
| `/execute-plan` | superpowers:executing-plans | Execute plan in batches with review checkpoints |
| `/subagent-dev` | superpowers:subagent-driven-development | Execute plan with subagent per task (same session) |
| `/git-worktree` | superpowers:using-git-worktrees | Create isolated workspace before feature work |
| `/debug` | superpowers:systematic-debugging | 4-phase root-cause debugging |
| `/tdd` | superpowers:test-driven-development | RED-GREEN-REFACTOR during implementation |
| `/finish-branch` | superpowers:finishing-a-development-branch | When all tasks complete; merge/PR/keep/discard |
| `/code-review` | superpowers:requesting-code-review | Request review against plan between tasks |
| `/generate-release-artifacts` | generate-release-artifacts | Changelog, commit message, PR title/description |

## Workspace Structure

```
Workspace/
├── docs/
│   ├── plans/           # Design docs and implementation plans
│   ├── release-drafts/  # Changelog, PR drafts
│   └── lessons.md      # Project-specific rules (optional)
├── .worktrees/         # Git worktrees (project-local)
└── [your source dirs]
```

## Workflow

1. **Start a feature**: `/brainstorm` or "Help me plan this feature"
2. **Design approved**: `/write-plan` → saves to `docs/plans/YYYY-MM-DD-NNNNNN-{slug}-plan.md`
3. **Implement**: When on main/develop, run `/git-worktree` first. Then `/subagent-dev` or `/execute-plan`
4. **Complete**: `/finish-branch` → merge/PR/keep/discard

## Agent Behavior Rules

- **Plan before build** — 3+ steps or architectural decisions → plan mode first
- **Subagent strategy** — Offload research and parallel work to subagents
- **Self-improvement** — Update `docs/lessons.md` after user corrections (if present)
- **Verification** — Prove it works before marking done
- **Simplicity** — Minimal code changes; find root causes

## Project Overrides (Customize for Your Project)

Add workspace skill overrides in `.cursor/skills/` to customize:

- **Quality gates** — Define commands for lint, format, type-check, test
- **Spec references** — If your project has task specs (e.g. `docs/specs/`), reference them in plans
- **Branch rules** — Use worktree only when on main/develop; skip on feature branches
- **Lessons** — Path to project-specific rules (default: `docs/lessons.md`)

Example override structure in `.cursor/skills/`:

```
.cursor/skills/
├── brainstorming/SKILL.md      # Add spec lookup paths if needed
├── writing-plans/SKILL.md      # Add quality gates, project structure
├── executing-plans/SKILL.md    # Add quality gates
├── subagent-driven-development/SKILL.md
├── using-git-worktrees/SKILL.md
└── generate-release-artifacts/SKILL.md
```

## Quality Gates (Define for Your Project)

Replace with your project's commands:

- **Backend (Python):** `cd backend && uv run ruff check . && uv run ruff format --check . && uv run mypy app/ && uv run pytest`
- **Frontend (Node):** `yarn lint && yarn build && yarn test`
- **Other:** Adapt to your stack (cargo test, go test, etc.)
