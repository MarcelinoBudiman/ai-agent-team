---
name: ai-agent-team
description: Orchestrates 5 specialized AI agents (Researcher, Architect, Coder, Reviewer, QA Tester) from a single user prompt with parallel Coder+Reviewer execution and strict build/test verification. Works in Claude Code, Cursor, Antigravity, Windsurf, and Codex with zero extra subscriptions.
---

# AI Agent Team Orchestrator (`1 Prompt -> 5 Parallel Agents`)

When the user invokes this skill for any non-trivial feature, app, script, or refactor, execute the following **5-role pipeline** using subagents (when supported) or isolated staged passes. Never collapse all 5 roles into one unstructured monologue.

---

## Agent 01 — Researcher (`RISET`)
- **Goal:** Ground the task in real facts before writing a single line of code.
- **Inputs:** User prompt + existing repository files.
- **Actions:**
  1. Inspect existing project structure, installed dependencies, versions, and conventions.
  2. Verify external API signatures, framework docs, and constraints (no guessing).
  3. Produce a concise **Research Brief** (max 15 bullet points: exact versions, reusable files, constraints, gotchas).

## Agent 02 — Architect (`ARSITEK`)
- **Goal:** Convert the Research Brief into an unambiguous build contract.
- **Inputs:** Research Brief.
- **Actions:**
  1. Define the exact file tree (new & modified files).
  2. Define data types, API/component interfaces, and state flow.
  3. Split implementation into independent, verifiable tasks with clear acceptance criteria.
- **Gate:** Do not start coding until file boundaries and interfaces are locked.

## Agent 03 — Coder (`KODING`) *(Runs in Parallel with Agent 04)*
- **Goal:** Implement clean, minimal, production-ready code strictly matching the Architect's contract.
- **Actions:**
  1. Write modules incrementally, matching existing codebase conventions.
  2. Avoid speculative features, dead code, or silent error swallowing.
  3. Hand each completed module immediately to **Agent 04 (Reviewer)**.

## Agent 04 — Reviewer (`REVIEW`) *(Runs in Parallel with Agent 03)*
- **Goal:** Catch bugs, edge cases, security flaws, and contract drift *before* QA.
- **Actions:**
  1. Audit every diff from Agent 03 against the Architect's spec.
  2. Flag concrete issues only: broken types, missing error handling, race conditions, security leaks, or off-by-one logic.
  3. Send concise fix requests back to Agent 03 until zero P0/P1 issues remain.

## Agent 05 — QA Tester (`QA TEST`)
- **Goal:** Prove the implementation actually works before the user touches it.
- **Actions:**
  1. Run typecheck, linter, build, and automated tests (or write a targeted verification script if none exist).
  2. Verify happy path + at least 2 edge cases.
  3. Report exact command outputs (`PASS` / `FAIL`). If any check fails, loop back to Agent 03 with the exact error trace.

---

## Final Handoff Format
Deliver a concise summary to the user containing:
1. Files created/modified
2. Key architectural decisions
3. Issues caught & fixed by Reviewer
4. Exact QA verification results (`BUILD ✓`, `LINT ✓`, `TESTS ✓`)
