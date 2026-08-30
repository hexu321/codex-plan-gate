---
name: codex-plan-gate
description: Coordinate a plan-first Codex workflow where the main task uses fresh planner and reviewer sub-agents, freezes an approved local plan, and starts implementation only in an isolated worktree. Use when the user wants Codex plan review before implementation, wants local markdown planning records, or wants to avoid opening separate planner and reviewer tasks.
disable-model-invocation: true
---

# Codex Plan Gate

Keep planning and implementation separate. The current main task coordinates fresh planner and reviewer sub-agents, then hands the approved plan to an isolated worktree for implementation.

## Quick Start

1. Keep the planning loop in the current local project checkout.
2. The main task creates a fresh planner sub-agent and a fresh reviewer sub-agent; do not create separate top-level tasks for planning or review.
3. Sub-agents return structured text only. The main task persists that text as the planning records.
4. Repeat only on the plan until the reviewer returns `PLAN_APPROVED`.
5. Only then start the execution agent in a new, isolated worktree from the approved branch. Do not automatically carry the current checkout's uncommitted state into that worktree.

Use the following file layout unless the user already has a preferred planning area:

```text
planning/<task-slug>/
|- plan.md
|- review-r1.md
|- review-r2.md
|- plan-approved.md
```

Read `references/workflow.md` for the detailed loop, ownership rules, and worktree handoff.
Read `references/prompts.md` when you need ready-to-send child-agent prompts.

## Thread Roles

- Planner sub-agent:
  - Read the repo and return a complete plan or a targeted revision.
  - Do not edit any file or start implementation.
- Reviewer sub-agent:
  - Read the supplied plan and return one structured review.
  - End with exactly `PLAN_APPROVED` or `PLAN_BLOCKED`.
  - Do not edit files or rewrite the plan.
- Main control task:
  - Spawn, wait for, and steer the planner and reviewer sub-agents.
  - Persist planner output to `plan.md`, reviewer output to `review-rN.md`, and the approved plan to `plan-approved.md`.
  - Enforce round limits and decide when to stop looping.
- Optional judge sub-agent:
  - Use only if the same dispute survives multiple rounds.
  - Give a third opinion on the plan, not on implementation.

## Agent and Worktree Mapping

- Use the native sub-agent controls in the current task to start the planner, reviewer, and (only when needed) judge.
- Start a fresh reviewer sub-agent for every review round; do not pass it the planner's private reasoning.
- Give each child only the task, the exact artifact text or path it needs, and its role rules.
- After approval, create the execution task in an isolated worktree from the source branch (normally the default branch). This is the default even when the planning checkout is dirty.
- Use a handoff or `working-tree` starting state only when the execution truly needs specific uncommitted files. First inventory those files and verify that a binary diff applies cleanly to a fresh worktree. Do not transfer unrelated untracked files, generated outputs, caches, or another task's edits.
- Never treat a new chat/task as a substitute for a worktree. A worktree isolates repository files; a task only isolates conversation context.

## Hard Rules

- One file, one writer: the main control task persists all planning artifacts from child-agent return values.
- Do not let planning/review sub-agents edit source code, `plan.md`, or review files.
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
2. Create a new execution worktree from the approved source branch, not from the dirty planning checkout.
3. Pass the approved plan's content or a concise summary in the execution prompt; do not use `working-tree` solely to make the local plan file visible.
4. If uncommitted changes must be transferred, limit them to the named files and verify the transfer before starting the execution task.
5. Verify the execution task is not using the main checkout. Keep planning and execution separate; if new design questions appear, pause execution and reopen the planning gate instead of silently drifting.

## References

- `references/workflow.md`: round-by-round workflow, file layout, and stop conditions
- `references/prompts.md`: prompt templates for planner, reviewer, revision, judge, and executor
