---
name: codex-plan-gate
description: Coordinate a plan-first Codex workflow where one thread writes a local implementation plan, a second thread reviews that plan, and coding starts only after the plan is approved. Use when the user wants Codex/Codex, thread/thread, or thread/sub-agent mutual plan review before implementation, wants the plan stored in local markdown files, or wants to freeze an approved plan before opening an execution worktree.
---

# Codex Plan Gate

Keep planning and implementation separate. Use this skill to make Codex review and revise a plan until the plan is good enough to execute, then hand the approved plan to a separate execution thread.

## Quick Start

1. Keep the planning loop in the main local project checkout.
2. Create one planner thread and one reviewer thread.
3. Let the planner own `plan.md`.
4. Let the reviewer read `plan.md` and write `review-rN.md` or return a structured verdict in-thread.
5. Repeat only on the plan until the verdict is `PLAN_APPROVED`.
6. Start a separate execution thread in a worktree only after approval.

Use the following file layout unless the user already has a preferred planning area:

```text
planning/<task-slug>/
|- plan.md
|- review-r1.md
|- review-r2.md
|- plan-approved.md
```

Read `references/workflow.md` for the detailed loop and file ownership rules.
Read `references/prompts.md` when you need ready-to-send prompt templates.

## Thread Roles

- Planner thread:
  - Read the repo and write `plan.md`.
  - Revise `plan.md` after each blocked review.
  - Do not edit source code during the planning loop.
- Reviewer thread:
  - Read `plan.md`.
  - Return only `PLAN_APPROVED` or `PLAN_BLOCKED`.
  - Write only review notes, never rewrite `plan.md`.
- Main control thread:
  - Create and steer the planner and reviewer threads.
  - Enforce round limits and decide when to stop looping.
- Optional judge sub-agent:
  - Use only if subagents are allowed and the same dispute survives multiple rounds.
  - Give a third opinion on the plan, not on implementation.

## Tool Mapping

- Use `list_projects` to find the saved project.
- Use `create_thread` with `target.type=project` and `environment.type=local` for the planner and reviewer.
- Prefer two fresh local threads over `fork_thread` so the reviewer sees less prior reasoning.
- Use `send_message_to_thread` to pass plan paths, review files, or revised instructions.
- Use `read_thread` to collect outputs after each round.
- Use `create_thread` with `environment.type=worktree` only after plan approval.
- If the approved files are still uncommitted, use the execution worktree from `startingState.type=working-tree` so it can read the approved plan files.

## Hard Rules

- One file, one owner:
  - `plan.md` belongs to the planner.
  - `review-rN.md` belongs to the reviewer.
  - `plan-approved.md` is written only after approval.
- Do not let the reviewer edit `plan.md`.
- Do not let the planner start coding before `PLAN_APPROVED`.
- Treat review as a gate for must-fix issues only. Do not block forever on style preferences or speculative improvements.
- Stop after 2 to 3 review rounds unless the user explicitly wants a longer planning cycle.
- If the same objection repeats twice, either resolve it in the main control thread or ask for a third opinion if subagents are permitted.

## Approval Standard

Approve the plan only when it names:

- target files or modules
- expected code changes
- validation steps and tests
- risks or unknowns
- explicit non-goals or boundaries

Reject the plan when it is missing critical file ownership, validation steps, rollout safety, or the blocker is concrete enough that implementation would likely thrash.

## Execution Handoff

When the final verdict is `PLAN_APPROVED`:

1. Freeze the final plan in `plan-approved.md`.
2. Start a new execution thread in a worktree.
3. Give the execution thread only the approved plan and the repo context it needs.
4. Keep planning and execution separate; if new design questions appear, pause execution and reopen the planning gate instead of silently drifting.

## References

- `references/workflow.md`: round-by-round workflow, file layout, and stop conditions
- `references/prompts.md`: prompt templates for planner, reviewer, revision, and executor
