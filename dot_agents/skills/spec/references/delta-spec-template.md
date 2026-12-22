# Delta spec template

Use this template for a change to an existing project (`SPEC-<change>.md`). A delta spec covers only what changes. Everything it does not mention inherits from the base spec. Remove the bracketed guidance from the final spec.

```markdown
# Spec delta: [Change name]

Base spec: [repo-relative path, such as SPEC.md]

## Objective
[The change and why it is needed. One short paragraph.]

## Current behavior
[What the system does today. Link the relevant base spec section or code location.]

## Desired behavior
[What will be true after the change.]

## Constraints
[Only additions or changes to the base spec's stack, commands, conventions, or boundaries. Write "None" if the base spec applies unchanged.]

## Acceptance criteria
- [ ] AC1 [Observable condition a reviewer can check]
- [ ] AC2 [Existing behavior that must not change]

## Open decisions
[Unresolved questions that affect the outcome, scope, constraints, or acceptance criteria. Write "None" when the spec is ready.]
```

Guidance:

- Include at least one acceptance criterion that names existing behavior that must keep working.
- Keep one change per delta spec so its plan and build stay small.
