# CLAUDE.md — Superpowers Workflow

> Copy this file to your project root as `CLAUDE.md`. Customize for your project.

This workspace uses [Superpowers](https://github.com/obra/superpowers) for agentic development: brainstorming, bite-sized plans, TDD, and subagent-driven implementation.

## Pipeline

```
brainstorming → design approved → writing-plans → subagent-driven-development OR executing-plans → finishing-a-development-branch
```

## Source of Truth

- Orchestrator: `AGENTS.md`
- Plans: `docs/plans/` (design docs and implementation plans)
- Lessons: `docs/lessons.md` (optional — project-specific rules)
- Worktree directory: `.worktrees/` (project-local). Verify ignored before creation.

## Agent Behavior Rules

1. **Plan before build** — 3+ steps or architectural decisions → plan mode first
2. **Subagent strategy** — Offload research and parallel work to subagents
3. **Self-improvement** — Update `docs/lessons.md` after user corrections (if present)
4. **Verification** — Prove it works before marking done
5. **Elegance** — For non-trivial changes, ask "Is there a more elegant way?"
6. **Autonomous bug fixing** — Fix bugs without hand-holding
7. **Simplicity** — Minimal code; root causes; senior standards

## Workflow

- **New feature**: `/brainstorm` or "help me plan X" → design → `/write-plan` → (if on main/develop: `/git-worktree`) → `/subagent-dev` or `/execute-plan` → `/finish-branch`
- **Bug fix**: Fix directly; use `/debug` for systematic root-cause analysis
- **Research**: When brainstorming, apply Ref, Context7, Exa MCP when available

## Quality Gates (Define for Your Project)

Replace with your project's commands:

- **Backend (Python):** `cd backend && uv run ruff check . && uv run ruff format --check . && uv run mypy app/ && uv run pytest`
- **Frontend (Node):** `yarn lint`, `yarn build`, `yarn test`
- **Other:** Adapt to your stack (cargo test, go test, etc.)
