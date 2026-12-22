---
name: spec
description: Writes a reviewable software specification from a request and the repository context. Use when the user explicitly invokes the spec skill to define a project or a follow-up change.
---

Define what the work must achieve and how the user will judge it. Finish with a spec for review.

## Workflow

1. Read the project instructions, the relevant code and project commands, and any existing root-level `SPEC.md` or `SPEC-*.md`. Ask about unresolved decisions that affect the outcome, scope, constraints, or acceptance criteria. Derive current behavior and conventions from the repository.
2. If the request spans several independently testable capabilities, agree on the capability boundaries and dependencies before fleshing out the spec.
3. Write the spec in the repository root unless the user specifies another path:
   - For the first project spec, use `SPEC.md`.
   - For a change to an existing project, use `SPEC-<change>.md` with a short kebab-case slug. Reference the base spec, explain current and desired behavior, and preserve the base spec. If the default name is already used for different work, choose an unused change slug. Revise an existing spec in place when the user asks to revise it.
4. For a project spec, read `references/spec-template.md` and cover the objective and intended users, scope, relevant stack and structure, project commands and conventions, testing strategy, boundaries, and observable acceptance criteria. For a delta spec, read `references/delta-spec-template.md` and include the changed behavior, relevant constraints, and acceptance criteria. Surface material open decisions before treating either spec as ready.
5. Give each acceptance criterion a unique ID within its spec (`AC1`, `AC2`, …). When revising a spec, keep IDs stable through reordering or rewording. Assign new criteria fresh IDs without renumbering the rest.
6. Give the user the spec path and the decisions it captures. Stop for review. When the session is read-only, provide the draft and intended path in the response.

## Verify

Confirm each acceptance criterion has a distinct ID and describes an outcome a reviewer can check. Distinguish facts from unresolved decisions. The next stage is an explicit invocation of the `workplan` skill with `<spec-path>` (matching the host's skill invocation syntax).
