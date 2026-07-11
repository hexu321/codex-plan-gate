# Codex Plan Gate Workflow

## File Layout

Use a per-task folder so each planning loop is isolated:

```text
planning/<task-slug>/
|- plan.md
|- review-r1.md
|- review-r2.md
|- plan-approved.md
```

Use more `review-rN.md` files only when a third round is truly needed.

## Role Ownership

- Planner and reviewer sub-agents return text only; they do not write to the workspace.
- The main control task writes `plan.md`, `review-rN.md`, and `plan-approved.md` from those returns.
- The execution agent owns source code changes only after approval and only in its isolated worktree.

Do not let two threads edit the same file in the same phase.

## Recommended Loop

1. Pick a `task-slug`.
2. Start a fresh planner sub-agent in the current local task.
3. Ask it to read the repo and return a complete plan.
4. Save that return as `planning/<task-slug>/plan.md`.
5. Start a fresh reviewer sub-agent with the user request, plan, and review standard, but not the planner's conversation history.
6. Save its return as `review-r1.md`; it must end with one final verdict:
   - `PLAN_APPROVED`
   - `PLAN_BLOCKED`
7. If blocked, start a fresh planner sub-agent with `plan.md` and the review text, and save its targeted revision back to `plan.md`.
8. Repeat with a new reviewer and `review-r2.md` only if needed.
9. When approved, copy the final plan to `plan-approved.md`.
10. Create the execution task in an isolated worktree from the source branch. Include the approved plan text or a concise implementation brief in its prompt.
11. Use `startingState.type=working-tree` only when named uncommitted files are required by execution. Before doing so, inventory the files and verify their binary diff applies cleanly to a fresh worktree. Never transfer unrelated untracked files, caches, generated outputs, or another task's edits.

## Why Planning Uses the Local Checkout

During the planning loop, the main task keeps the authoritative artifacts in the local checkout. It passes only the necessary task context and artifact contents or paths to each child, avoiding both multiple windows and hidden shared reasoning.

Create a worktree only after approval, when isolation is useful for code edits.

## When to Use a Worktree

Use a worktree for the execution agent when:

- the implementation may touch many files
- you want isolated code changes

Do not use a worktree just to review the plan. Do not allow an execution agent to write in the shared checkout.

## Choosing the Starting State

Default to the source branch (usually the repository default branch). A dirty planning checkout often contains unrelated local edits and large untracked note or cache directories; transferring that full state makes worktree initialization fragile and defeats isolation.

The approved plan does not need to exist as a file in the new worktree. Pass the plan content or a focused implementation brief to the execution task, then let it create only the artifacts it owns.

Choose `working-tree` only if execution must consume a small, explicitly named set of uncommitted files. Verify the transfer first with a clean probe worktree and `git apply --check` using a binary diff. If the probe cannot be cleanly limited, keep the files in the main checkout and start the execution worktree from the branch.

## Reviewer Standard

The reviewer is not a co-author. The reviewer should:

- block only on must-fix plan issues
- cite concrete files, modules, interfaces, or test gaps
- avoid rewriting the whole plan unless the structure is fundamentally wrong
- avoid starting implementation

## Stop Conditions

Stop the planning loop when any of the following is true:

- the reviewer returns `PLAN_APPROVED`
- the same blocker repeats for two rounds and no new evidence appears
- the user decides the plan is good enough
- the planning loop reaches three rounds and further looping is unlikely to add value

## Deadlock Handling

If planner and reviewer keep disagreeing:

1. summarize the exact disputed point
2. check the code or docs directly in the main control task
3. ask one fresh judge sub-agent for a third opinion
4. decide whether to revise the plan or stop and ask the user
