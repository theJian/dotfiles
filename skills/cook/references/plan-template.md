# Plan and checklist templates

Use these templates for `tasks/plan.md` and its companion `todo.md`. The `build` skill reads both files, so keep the `Source spec:` line, the task IDs, and the section labels exactly as shown. Remove the bracketed guidance from the final files.

## plan.md

```markdown
# Plan: [Change name]

Source spec: [repo-relative path, such as SPEC.md or SPEC-<change>.md]

## Summary
[What this plan delivers, in one short paragraph.]

## Implementation decisions
- [Decision and its reason]

## Risks
- [Risk]: [How the plan reduces or detects it]

## PR stack

Base: [target branch]

### P1: [First reviewable outcome]
- Branch: feat/[topic]-[concern]
- Tasks: T1, T2
- Depends on: None
- Review focus: [What the reviewer should check in this diff]

### P2: [Outcome that builds on P1]
- Branch: feat/[topic]-[next-concern]
- Tasks: T3
- Depends on: P1
- Review focus: [What this adds and why it needs P1]

## Tasks

### T1: [Short title naming one outcome]
- Covers: AC1
- Acceptance criteria:
  - [Observable condition]
- Verification:
  - [Exact command or manual step]
- Prerequisites: None
- Files likely touched: [paths]

### T2: [Short title naming one outcome]
- Covers: AC1, AC2
- Acceptance criteria:
  - [Observable condition]
- Verification:
  - [Exact command or manual step]
- Prerequisites: T1
- Files likely touched: [paths]

### T3: [Short title naming one dependent outcome]
- Covers: AC2
- Acceptance criteria:
  - [Observable condition]
- Verification:
  - [Exact command or manual step]
- Prerequisites: T2
- Files likely touched: [paths]

### C1: [Final integration checkpoint]
- Verification:
  - [Exact command or manual step that checks the integrated result]
- Prerequisites: T1, T2, T3
```

## todo.md

```markdown
# Todo: [Change name]

- [ ] T1 [Short title]
- [ ] T2 [Short title]
- [ ] T3 [Short title]
- [ ] C1 [Final integration checkpoint]
```

## Criterion coverage

Replace the example IDs with those from the selected spec. For a delta, use only its criteria, including behavior to preserve. A task can cover several criteria, and several tasks can contribute to one criterion. Omit `Covers:` from checkpoints and the status checklist.

## Task sizing

Split a task when any of these is true:

- It touches more than about five files.
- It needs more than three acceptance criteria.
- Its title joins two outcomes with "and".
- It spans two independent subsystems.

Order tasks so that prerequisites come first and the riskiest or most uncertain work comes early. Add a checkpoint after a group of tasks that must work together, or after a risky task.

## PR boundaries

Use just P1 for a change that is easy to review together. Split when a distinct concern depends on earlier work and each parent can pass its checks on its own. Prefer vertical slices. Keep behavior, its tests, and related documentation together. A PR can contain several atomic task commits. Plan unrelated work separately.

- Use unique PR IDs and valid, distinct branch names following repository conventions. P1 targets Base. Each subsequent PR targets the immediately preceding branch.
- Read the PR task lists in order. Concatenating them must reproduce every implementation task exactly once in plan order. Each prerequisite must be satisfied within the same PR or earlier in the chain.
- Keep checkpoints in the task sequence and checklist only. Run them against the preceding work. The final checkpoint verifies the full stack.
