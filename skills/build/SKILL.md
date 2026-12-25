---
name: build
description: Executes the remaining tasks in an existing implementation plan on planned branches with one commit per verified task and optional draft PR submission. Use when the user explicitly invokes the build skill to implement a reviewed plan.
---

# Build the remaining plan

An explicit invocation authorizes execution of the selected plan including its planned local branches and one local Git commit per completed implementation task. Use `/build [<plan-path>]` for local work. Only a standalone trailing `pr` argument (`/build pr` or `/build <plan-path> pr`) authorizes pushing the planned branches and creating or updating draft PRs in this workflow. Work through all pending tasks unless the user limits the run or a blocker prevents safe progress.

## Preflight

1. Read the supplied plan path or default to `tasks/plan.md`. Read its sibling `todo.md` and the specification named by `Source spec:`, relative to the repository root. Confirm that the plan matches the requested change, that task IDs and order agree with the checklist, and that prerequisites are defined and ordered. Stop with the specific missing or mismatched input if these checks fail. Consult the `spec` or `cook` skill for the respective missing artifact.
2. Check Git status and the staged diff. Proceed with an empty index and no pending changes beyond the selected spec, plan, or checklist, or their earlier versions explicitly referenced by the plan. If unrelated changes or edits from a failed task are present, report them and ask how to handle them before making commits. Preserve existing changes.
3. If the session is read-only, report preflight results and remaining tasks. If all items are checked and submission was not requested, report that outcome without creating a commit.
4. For a `## PR stack` plan, read [references/stack-execution.md](references/stack-execution.md) and follow its preflight, branch, and submission rules. Older plans without this section retain the current-branch local workflow. For `/build pr` on an older plan, request a reviewed PR mapping from `cook` before execution.

## Execute in dependency order

Keep the spec, plan, and checklist local. Never stage or commit them, even if Git already tracks them.

Follow checklist order, including intervening checkpoints. For plans with a PR stack, enter the assigned branch before editing and verify each completed PR against its parent before advancing. For each unchecked implementation task whose prerequisites are complete:

1. Read its acceptance criteria and inspect the affected code and tests. For behavior changes, demonstrate the expected failure with a focused test, make the smallest implementation that passes it, and clean up as needed. For work without a meaningful failing test, use the task's verification steps.
2. Run focused checks and the project's applicable regression and build checks. Stop if the task cannot be verified or requires an unresolved decision or separate authorization. Leave the task unchecked and describe any in-progress edits.
3. Inspect the diff. Stage only the implementation and test changes for this task using explicit paths. Verify the staged diff excludes all planning files, then commit the staged changes. If the host blocks Git writes, use its permission flow for the specific staging or commit operation when available. If a commit fails and no commit was created, undo only staging from this attempt, preserving implementation edits and any other work. Report the failure before attempting the next task.
4. Confirm the commit contains only the intended task changes, then mark the task complete in `todo.md`. Continue with the next eligible task or checkpoint. If unchecked items remain and none can proceed, report the dependency blocker.

## Definition of Done

Checkpoints (IDs such as `C1`) are verification-only. Once their prerequisites are complete, run their verification steps against the integrated implementation within scope. Stop if verification fails or is blocked.

Apply the spec, project instructions, and relevant criteria below.

- Correctness — Acceptance criteria, runtime behavior, regression tests, and edge cases.
- Quality — Maintainability, project conventions, linting, and unnecessary changes.
- Integration — Compatibility, migrations, and interactions with existing systems.
- Documentation — Public interfaces and user-facing behavior.
- Ship-readiness — Security, failure handling, and observability.

Mark a checkpoint complete in `todo.md` locally only with concrete evidence for every applicable requirement. Never create a checkpoint commit, including for the final checkpoint. Never weaken requirements or tests.

After final verification, publish only if the invocation included the trailing `pr` argument and the submission checks pass. Report completed and pending tasks, verification results, current commit hashes grouped by branch, and any PR URLs or publication failures. Never merge or deploy as part of this workflow.
