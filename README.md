# Guidelines to Using AI Workflow

How to use the AI workflow effectively. Based on [Superpowers](https://github.com/obra/superpowers) — project-agnostic skills for agentic development across all projects.

**Note:** The skills in this project are overrides/customizations of Superpowers. For the full list of skills (including those not overridden here, such as `/debug`, `/tdd`, `/finish-branch`, `/code-review`), see the [Superpowers repository](https://github.com/obra/superpowers).

---

## Table of Contents

- [How to Use the AI Workflow](#how-to-use-the-ai-workflow)
- [Step 1: Before You Start](#step-1-before-you-start)
- [Step 2: Design](#step-2-design)
- [Step 3: Plan](#step-3-plan)
- [Step 4: Execute](#step-4-execute)
- [Step 5: Complete](#step-5-complete)
- [Commands Reference](#commands-reference)
- [Skills Reference](#skills-reference)
- [execute-plan vs subagent-dev](#execute-plan-vs-subagent-dev)
- [Project Customization](#project-customization)
- [Installation](#installation)
- [File Structure](#file-structure)
- [FAQ](#faq)

---

## How to Use the AI Workflow

Follow this flow for features, refactors, or any non-trivial work:

```
/brainstorm  →  /write-plan  →  /git-worktree  →  /subagent-dev or /execute-plan  →  /finish-branch
```

**Design → Plan → Execute → Complete.** Each step has guidelines below.

---

## Step 1: Before You Start

### Prerequisites

- **Superpowers:** Install in Cursor Agent chat: `/plugin-add superpowers`
- **Recommended MCP servers** (improve research and code navigation):
  - **Ref MCP** (documentation search/read): https://docs.ref.tools/install/index
  - **Exa MCP** (web + code search): https://exa.ai/docs/reference/exa-mcp
  - **Context7 MCP** (up-to-date library docs): https://context7.com/docs/installation
  - **Repomix MCP** (repository packing, architecture analysis): https://repomix.com/guide/installation
  - **Tilth MCP** (code intelligence): tilth_search, tilth_read, tilth_files, tilth_edit, tilth_deps — prefer over Read, Grep, Glob

### MCP Quick Config

Add this to your MCP client config:

```json
{
  "mcpServers": {
    "Ref": {
      "type": "http",
      "url": "https://api.ref.tools/mcp?apiKey=YOUR_REF_API_KEY"
    },
    "exa": {
      "type": "http",
      "url": "https://mcp.exa.ai/mcp"
    },
    "context7": {
      "url": "https://mcp.context7.com/mcp",
      "headers": {
        "CONTEXT7_API_KEY": "YOUR_CONTEXT7_API_KEY"
      }
    },
    "repomix": {
      "command": "npx",
      "args": ["-y", "repomix", "--mcp"]
    },
    "tilth": {
      "args": ["tilth", "--mcp", "--edit"],
      "command": "npx"
    }
  }
}
```

Replace `YOUR_REF_API_KEY` and `YOUR_CONTEXT7_API_KEY` with your API keys.

**Guideline:** Set up MCP servers before starting; they improve brainstorming research and code navigation.

---

## Step 2: Design

**Command:** `/brainstorm` or "Help me plan this feature"

### What to do

1. Start with `/brainstorm` before any creative work — features, components, refactors, config changes.
2. Answer clarifying questions one at a time.
3. Review the proposed approaches and choose one.
4. Explicitly approve the design (e.g., "proceed", "looks good", "I accept") before moving on.

### Guidelines

- **Design before code.** Do not skip to implementation.
- **Do not approve until you are satisfied.** The agent will not invoke `/write-plan` until you explicitly approve.
- **Bug fixes:** Skip brainstorming; fix directly. Use `/debug` for systematic root-cause analysis.

---

## Step 3: Plan

**Command:** `/write-plan`

### What to do

1. After design approval, run `/write-plan`.
2. Review the implementation plan in `docs/plans/YYYY-MM-DD-NNNNNN-{slug}-plan.md`.
3. Explicitly approve the plan before execution (e.g., "proceed", "go ahead").

### Guidelines

- **Plan approval is required.** Do not invoke `/execute-plan` or `/subagent-dev` until you approve the plan.
- **If design is still Draft or has open questions,** go back to `/brainstorm` first.
- Plans include bite-sized tasks with exact file paths and TDD phases (red → green).

---

## Step 4: Execute

**Commands:** `/git-worktree` → `/subagent-dev` or `/execute-plan`

### What to do

1. **If on main/develop:** Run `/git-worktree` to create an isolated branch. **If already on a feature branch:** Skip worktree.
2. Choose execution mode:
   - **Same session, continuous progress:** `/subagent-dev`
   - **Separate session, human checkpoints:** `/execute-plan`
3. Let the agent run tasks. For `/execute-plan`, review each batch and give feedback before the next.

### Guidelines

- **Use worktree for feature work when on main/develop.** Keeps main clean.
- **Quality gates run once after all tasks.** All must pass before marking complete.
- **Tasks are independent?** Prefer `/subagent-dev`. **Tightly coupled or want per-batch review?** Prefer `/execute-plan`.

---

## Step 5: Complete

**Command:** `/finish-branch`

### What to do

1. When all tasks are done and quality gates pass, run `/finish-branch`.
2. Choose: merge, open PR, or discard.

### Guidelines

- **Verify before completing.** Never mark done without proving it works.
- **Release prep:** Use `/generate-release-artifacts` for changelog, commit message, PR title/description → `docs/release-drafts/`.

---

## Commands Reference

| Command                       | What It Does                                                                                     |
| ----------------------------- | ------------------------------------------------------------------------------------------------ |
| `/brainstorm`                 | Design exploration before any creative work. Asks questions, runs research, proposes approaches. |
| `/write-plan`                 | Creates bite-sized implementation plan in `docs/plans/`.                                         |
| `/execute-plan`               | Executes plan in batches with human checkpoints (separate session).                              |
| `/subagent-dev`               | Executes plan with fresh subagent per task + two-stage review (same session).                    |
| `/git-worktree`               | Creates isolated workspace before feature work.                                                  |
| `/finish-branch`              | Completes development: merge, PR, or discard.                                                    |
| `/generate-release-artifacts` | Changelog, commit message, PR title/description → `docs/release-drafts/`.                        |
| `/debug`                      | 4-phase root-cause debugging.                                                                    |
| `/tdd`                        | RED-GREEN-REFACTOR during implementation.                                                        |
| `/code-review`                | Request review against plan between tasks.                                                       |

---

## Skills Reference

### brainstorming

**Command:** `/brainstorm`

Explores context, asks questions, runs research (Ref, Context7, Exa MCP), proposes 2–3 approaches, writes design doc (Draft → Approved), invokes writing-plans after approval.

**Full doc:** [brainstorming/SKILL.md](brainstorming/SKILL.md)

---

### writing-plans

**Command:** `/write-plan`

**Precondition:** Design doc with **Status: Approved**. Writes bite-sized tasks with file paths, TDD phases, quality gates. Saves to `docs/plans/YYYY-MM-DD-NNNNNN-{slug}-plan.md`.

**Full doc:** [writing-plans/SKILL.md](writing-plans/SKILL.md)

---

### executing-plans

**Command:** `/execute-plan`

Executes plan in **separate session**. Batches (default 3 tasks), reports, waits for human feedback. Uses Tilth, Repomix for code navigation.

**Full doc:** [executing-plans/SKILL.md](executing-plans/SKILL.md)

---

### subagent-driven-development

**Command:** `/subagent-dev`

Executes plan in **same session**. Fresh subagent per task, two-stage review (spec compliance → code quality), continuous progress.

**Full doc:** [subagent-driven-development/SKILL.md](subagent-driven-development/SKILL.md)

---

### generate-release-artifacts

**Command:** `/generate-release-artifacts`

Generates changelog, conventional commit, PR title, PR description → `docs/release-drafts/`.

**Full doc:** [generate-release-artifacts/SKILL.md](generate-release-artifacts/SKILL.md)

---

## execute-plan vs subagent-dev

| Aspect                | `/execute-plan`                         | `/subagent-dev`                      |
| --------------------- | --------------------------------------- | ------------------------------------ |
| **Session**           | Separate session (often in worktree)    | Same session                         |
| **Who does the work** | Single agent (you)                      | Fresh subagent per task              |
| **Human involvement** | Human-in-the-loop at every batch        | No human-in-loop between tasks       |
| **Batch size**        | Default 3 tasks; 1 for high-risk         | One task at a time                   |
| **Review**            | Quality gates only                      | Spec compliance + code quality       |
| **Progress**          | Report → wait for feedback → next batch | Continuous; controller drives flow   |

**Choose `/execute-plan` when:** Separate session, review each batch, or tightly coupled tasks.

**Choose `/subagent-dev` when:** Same session, continuous progress, or mostly independent tasks.

---

## Project Customization

Override skills in `.cursor/skills/` to add:

- **Spec references** — e.g. `docs/specs/` or `backend/docs/[platform]/` for task workflows
- **Quality gates** — e.g. `cd backend && uv run ruff check . && uv run pytest` or `yarn lint && yarn test`
- **Branch rules** — Use worktree only when on `main`/`develop`; skip on feature branches
- **Lessons** — `docs/lessons.md` for project-specific rules and prior corrections

Create `AGENTS.md` and optionally `CLAUDE.md` in the project root. See [AGENTS-TEMPLATE.md](./AGENTS-TEMPLATE.md) and [CLAUDE-TEMPLATE.md](./CLAUDE-TEMPLATE.md).

---

## Installation

### Option A: Copy to Project

Copy the `ai-workflow/` folder into your project as `.cursor/skills/` (or a subfolder). Override specific skills per project.

### Option B: Symlink or Reference

Symlink or reference `ai-workflow/` from each project's `.cursor/skills/` so updates propagate.

### Option C: Global Skills

Place in a shared location (e.g. `~/.cursor/skills/` or `$CODEX_HOME/skills/`) and reference from projects.

---

## File Structure

```
ai-workflow/
├── README.md                    ← You are here
├── AGENTS-TEMPLATE.md           ← Copy to project root as AGENTS.md
├── CLAUDE-TEMPLATE.md           ← Copy to project root as CLAUDE.md (optional)
├── brainstorming/
│   └── SKILL.md
├── writing-plans/
│   └── SKILL.md
├── executing-plans/
│   └── SKILL.md
├── subagent-driven-development/
│   ├── SKILL.md
│   ├── implementer-prompt.md
│   ├── spec-reviewer-prompt.md
│   └── code-quality-reviewer-prompt.md
├── using-git-worktrees/
│   └── SKILL.md
└── generate-release-artifacts/
    └── SKILL.md
```

---

## FAQ

### Which command do I use first?

**Start a feature:** `/brainstorm` or "Help me plan this feature" in Agent chat.

**Bug fix:** Fix directly; use `/debug` for systematic root-cause analysis.

### Where do plans go?

Design docs: `docs/plans/YYYY-MM-DD-NNNNNN-{slug}-design.md` (Status: Draft → Approved)

Implementation plans: `docs/plans/YYYY-MM-DD-NNNNNN-{slug}-plan.md`

### Do I need a worktree?

**Yes** for feature work when on main/develop. Run `/git-worktree` before `/subagent-dev` or `/execute-plan`. When already on a feature branch, skip worktree.

### execute-plan vs subagent-dev — which one?

- **Same session, continuous progress:** `/subagent-dev`
- **Separate session, human checkpoints:** `/execute-plan`

### What if the agent makes a mistake?

Add it to `docs/lessons.md` in your project. Implementers and brainstormers read it at session start (if the file exists).

### What are quality gates?

Define per project in AGENTS.md or plan header. Examples:

- **Python:** `cd backend && uv run ruff check . && uv run ruff format --check . && uv run mypy app/ && uv run pytest`
- **Node:** `yarn lint && yarn build && yarn test`

Run **once** after all tasks complete. All must pass before marking implementation complete.
