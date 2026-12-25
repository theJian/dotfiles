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

### C1: [Checkpoint name]
- Verification:
  - [Exact command or manual step that checks the integrated result]
- Prerequisites: T1, T2
```

## todo.md

```markdown
# Todo: [Change name]

- [ ] T1 [Short title]
- [ ] T2 [Short title]
- [ ] C1 [Checkpoint name]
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
