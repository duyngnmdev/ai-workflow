# Code Quality Reviewer Prompt Template

Use this template when dispatching a code quality reviewer subagent.

**Purpose:** Verify implementation is well-built (clean, tested, maintainable)

**Only dispatch after spec compliance review passes.**

```
Task tool (superpowers:code-reviewer):
  Use template at requesting-code-review/code-reviewer.md

  WHAT_WAS_IMPLEMENTED: [from implementer's report]
  PLAN_OR_REQUIREMENTS: Task N from [plan-file]
  FILES_CHANGED: [from implementer's report — paths to modified/created files]
  DESCRIPTION: [task summary]

  QUALITY_GATES: |
    [Define per project. Examples:]
    Backend (Python, from project root): cd backend && uv run ruff check . && uv run ruff format --check . && uv run mypy app/ && uv run pytest
    Frontend (Node, from frontend/): yarn lint && yarn build && yarn test
    Node (from project root): npm test
    Rust: cargo test
```

**Note:** Do NOT instruct the reviewer to run quality gates — gates run once by controller after all tasks complete. Focus the reviewer on code quality (clean, tested, maintainable).

**Code reviewer returns:** Strengths, Issues (Critical/Important/Minor), Assessment
