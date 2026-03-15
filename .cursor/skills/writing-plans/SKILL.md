---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Overview

Write comprehensive implementation plans assuming the engineer has zero context for the codebase and questionable taste. Document everything they need to know: which files to touch for each task, complete code, test commands with expected output, docs to check, and how to verify each step. Give them the whole plan as bite-sized tasks. DRY. YAGNI. TDD. One file per task.

Assume they are a skilled developer but know almost nothing about this toolset or problem domain. Assume they don't know good test design. **Spell everything out.** Full commands with flags, not just tool names.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Context:** This should be run in a dedicated worktree when on main/develop (created by using-git-worktrees skill).

**Save plans to:** `docs/plans/YYYY-MM-DD-NNNNNN-<feature-name>-plan.md`

**Filename convention:** `YYYY-MM-DD-NNNNNN-<feature-name>-plan.md`

- **YYYY-MM-DD** — today's date
- **NNNNNN** — 6-digit per-day sequence (000001, 000002, …). List `docs/plans/` for that date (files matching `YYYY-MM-DD-`), parse the numeric segment from each filename, take max + 1. If none exist, use `000001`. Do NOT use placeholders — always derive from existing files.

**For projects with task specs:** If AGENTS.md or workspace overrides define spec paths (e.g. `docs/specs/`), read those specs before writing the plan when the task falls within their scope. Plans must follow spec workflow steps.

---

## Design Approval Gate (REQUIRED)

**Before creating a plan, verify the design doc has Status: Approved.**

- The design doc must exist at `docs/plans/YYYY-MM-DD-NNNNNN-<topic>-design.md` (same filename convention) with **Status: Approved** in the header.
- If the design has **Status: Draft** or **Open Questions** remain unresolved, do NOT create the plan. Instead, direct the user back to brainstorming to resolve open questions and get explicit approval.
- If no design doc exists, direct the user to run `/brainstorm` first.

---

## Core Principles

**TDD — write first, run once.** Per `docs/lessons.md` (if present): tests are written during tasks but run only once in Final Verification.

- Write the failing test → write minimal implementation (do not run per task)
- Tests execute in Final Verification (quality gates) after all tasks complete
- One test per behavior, one assertion per test. One file per task.

**Dependency-ordered.** Tasks must be sequenced so each builds on a working foundation. No task should require touching more than one file at a time.

**Complete code.** No "add validation here" placeholders. Every code block is copy-pasteable and complete.

**Exact commands.** Include full commands with flags and expected output (PASS / FAIL with the specific error message).

**Quality gates run once after all tasks complete.** Add a single **Final Verification** section at the end of the plan. Do NOT include "Run quality gates" in each task.

---

## Bite-Sized Task Granularity

Each step is one action (2–5 minutes):

- "Write the failing test" — step
- "Write minimal implementation" — step

(No per-task run steps. Tests run in Final Verification only.)

---

## Plan Document Header

Every plan MUST start with this header:

```markdown
# [Feature Name] Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans OR superpowers:subagent-driven-development (per user choice) to implement this plan task-by-task.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about the approach]

**Tech Stack:** [Key technologies/libraries]

**Quality Gates:** [Full commands — define per project. Example: `npm test` or `pytest` or `cd backend && uv run ruff check . && uv run pytest`] — run **once** after all tasks complete.

**Project Structure:**

- Source: [e.g. `src/` or `backend/app/`]
- Tests: [e.g. `tests/` or `backend/tests/`]
- Docs: `docs/`

---
```

For projects with specs, add:

```markdown
**Spec:** [path to spec file] — plan steps follow the workflow in §[N].
```

---

## Task Structure

````markdown
### Task N: [Component Name]

**Context:** [1-2 sentences on what this task achieves and why it comes here in the sequence]

**Files:**

- Create: [exact path]
- Modify: [exact path] (lines X–Y if known)
- Test: [exact path]

**Step 1: Write the failing test**

[Complete, copy-pasteable test code]

**Step 2: Write minimal implementation**

[Complete, copy-pasteable implementation code]

> **Tests:** Do not run tests per task. Tests execute in Final Verification (quality gates) after all tasks complete.
````

---

## Error Scenarios

For each error scenario in the spec (or that you identify), include a dedicated task:

````markdown
### Task N: Error Handling — [Scenario Name]

**Spec reference:** §[N] — [Error scenario description] (if applicable)

**Step 1: Write the failing test**

[Test that expects the error]

**Step 2: Write minimal implementation**

(Same 2-step pattern as above.)
````

---

## Final Verification (required in every plan)

Add this section at the end of the plan, before Plan Approval Gate:

- **Heading:** `## Final Verification (after all tasks complete)`
- **Content:** Run full quality gates once. Use the commands from the plan header. Define per project (e.g. `npm test`, `pytest`, `cd backend && uv run ruff check . && uv run pytest`).
- **Rules:** If any check fails: fix the issues, then re-run the full gate. Repeat until all pass. Never re-run without applying fixes first.

---

## Remember

- Exact file paths always
- Complete, copy-pasteable code — no placeholders
- Exact commands with expected output (both PASS and FAIL cases)
- One file per task, dependency-ordered
- TDD phases must be explicitly separated — never combine red + green
- One test per behavior, one assertion per test
- Reference relevant skills with @ syntax
- Treat the plan doc as source of truth — if requirements change mid-implementation, update the plan first, then re-sync the agent

---

## Execution Handoff

**Plan approval gate (REQUIRED):** After saving the plan, do NOT offer execution options or invoke any implementation skill until the user has explicitly approved the plan.

<HARD-GATE>
**Implementation starts ONLY after the user chooses an execution method.** Saying "proceed", "I accept", or "looks good" approves the plan — it does NOT start implementation. You MUST offer the two options, ask "Which approach?", and WAIT for the user to choose before invoking execute-plan or subagent-driven-development. Do NOT edit code, run tasks, or implement anything until the user has explicitly selected Subagent-Driven or Parallel Session.
</HARD-GATE>

1. **Present the plan** — Summarize key tasks and file paths. Point to `docs/plans/<filename>.md`.
2. **Ask for review** — "Please review the plan. Once you've reviewed and want to proceed, say 'proceed', 'I accept', or 'looks good'."
3. **WAIT** — Do not invoke execute-plan or subagent-driven-development until the user explicitly approves. Answering a clarifying question is design scope — not plan approval.
4. **After plan approval** — Offer execution options and ask for choice. Do NOT start implementation yet:

**"Plan approved. Two execution options:**

**1. Subagent-Driven (this session)** — I dispatch a fresh subagent per task, review between tasks, fast iteration.

**2. Parallel Session (separate)** — Open a new session with executing-plans, batch execution with checkpoints.

**Which approach? (Reply with 1, 2, 'subagent-driven', or 'parallel session')"**

5. **WAIT for method choice** — Do not invoke any implementation skill until the user replies with their choice (e.g., "1", "subagent-driven", "2", "parallel session").
6. **Only after method choice** — Invoke the chosen skill and begin implementation.

**If Subagent-Driven chosen:**

- **REQUIRED SUB-SKILL:** Use `superpowers:subagent-driven-development`
- Stay in this session; fresh subagent per task + code review

**If Parallel Session chosen:**

- Guide them to open a new session in the worktree
- **REQUIRED SUB-SKILL:** New session uses `superpowers:executing-plans`
