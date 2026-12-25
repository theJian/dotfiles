---
name: cook
description: Turns a software specification into an implementation plan with PR boundaries and a task checklist. Use when the user explicitly invokes the cook skill to prepare work for the build skill.
---

# Prepare an implementation plan

Read the specification and the affected parts of the repository. Finish with a plan and checklist for review.

## Workflow

1. Use the spec path the user supplies, or the spec unambiguously identified by the current request. If both a base spec and a relevant delta are present, use the delta for the follow-up. If several specs plausibly match, ask which to use. If no spec can be selected, ask for the path or direct the user to the `spec` skill.
2. Check `tasks/plan.md` and `tasks/todo.md` before writing either. If an existing plan or checklist has unfinished work for a different change, ask where to save the new pair and preserve the old files. If the user is replanning the same change, keep completed task IDs and checkmarks that still reflect completed work.
3. Identify affected interfaces, dependencies, and material risks. Prefer small vertical slices that leave the code working and independently verifiable. Resolve decisions that would change the implementation or acceptance criteria before handing off.
4. Read `references/plan-template.md` for the plan and checklist formats, criterion coverage, and task sizing rules. Write `tasks/plan.md` with a `Source spec: <repo-relative path>` line near the top, a short summary, implementation decisions, and an ordered list of tasks keyed by ID (such as `T1`).
   - List the spec criterion IDs each task addresses on its `Covers:` line. Give the task its own acceptance criteria, verification commands or steps, and prerequisite task IDs.
   - Include a checkpoint where integration or risk warrants it. A checkpoint is a verification-only item with its own ID (such as `C1`), prerequisite task IDs, and verification steps. It changes no code.
   - End every plan with a final checkpoint that depends on all preceding work and verifies the integrated implementation against the full source spec and the `build` skill's Definition of Done.
5. Plan the PRs using the template and the `gh-stack` skill's `references/stack-design.md`. Record the intended base branch and group tasks by reviewable outcome. Inspect repository conventions and existing branches to choose names. Preserve completed layers when replanning. Leave Git unchanged.
6. Write the companion `tasks/todo.md` as the ordered status checklist. Use one `- [ ] T1 …` item per task and one `- [ ] C1 …` item per checkpoint, with matching IDs. When using a different location, keep the checklist beside the plan with the filename `todo.md`.
7. Share both paths and the proposed PRs in merge order. Explain what each adds and why it depends on its parent. Stop before implementation. When the session is read-only, return both drafts and their intended paths.

## Verify

Check that every acceptance criterion in the selected spec appears in at least one implementation task's `Covers:` line and that each ID refers to exactly one criterion. Check that the linked tasks and verification steps address the outcome. Fix missing or incorrect mappings before handoff. If a mapping remains ambiguous, flag the affected criteria for clarification.

Confirm every checklist item maps to one plan task, each prerequisite precedes its dependents, and every task has concrete acceptance criteria and verification steps. Validate the PR mapping against the template before handoff.

The next stage is an explicit invocation of the `build` skill (matching the host's skill invocation syntax), with the plan path if it differs from `tasks/plan.md`. Mention that `/build pr` (or `/build <plan-path> pr`) opts into publishing draft PRs after verification.
