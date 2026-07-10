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

- Planner thread owns `plan.md`.
- Reviewer thread owns `review-rN.md`.
- Main control thread owns the round transitions.
- Execution thread owns source code changes after approval.

Do not let two threads edit the same file in the same phase.

## Recommended Loop

1. Pick a `task-slug`.
2. Create `planning/<task-slug>/plan.md`.
3. Start planner thread A in the local project.
4. Ask A to read the repo and write or refine `plan.md`.
5. Start reviewer thread B in the same local project.
6. Ask B to read `plan.md` and produce `review-r1.md` with a final verdict:
   - `PLAN_APPROVED`
   - `PLAN_BLOCKED`
7. If blocked, send the review file path back to A and ask A to revise only the plan.
8. Repeat with `review-r2.md` if needed.
9. When approved, freeze the final plan as `plan-approved.md`.
10. Create execution thread D in a worktree and implement only from `plan-approved.md`.

## Why Planning Uses the Local Checkout

During the planning loop, both threads should see the same `plan.md` and `review-rN.md` files without copying state around. That is why planning stays in the shared local project checkout.

Create a worktree only after approval, when isolation is useful for code edits.

## When to Use a Worktree

Use a worktree for the execution thread when:

- the implementation may touch many files
- you want isolated code changes
- you want the approved plan files available through `startingState.type=working-tree`

Do not use a worktree just to review the plan.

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
2. check the code or docs directly in the main control thread
3. if allowed, ask one fresh sub-agent for a third opinion
4. decide whether to revise the plan or stop and ask the user
