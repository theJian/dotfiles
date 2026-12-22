# Project spec template

Use this template for the first project spec (`SPEC.md`). Fill each section from the request and the repository. Write "None" in a section that does not apply rather than deleting it, so reviewers can see that it was considered. Remove the bracketed guidance from the final spec.

```markdown
# Spec: [Project name]

## Objective
[What the project does, why it exists, and who uses it. One short paragraph.]

## Scope
- In scope: [Capabilities this spec covers]
- Out of scope: [Ideas deliberately excluded, one line each with the reason]

## Stack and structure
[Language, framework, and key dependencies with versions. Where source, tests, and docs live.]

## Commands
[Exact commands with flags, taken from the repository or agreed with the user.]
- Build: `[command]`
- Test (full suite): `[command]`
- Test (single test or file): `[command]`
- Lint and format: `[command]`

## Conventions
[Naming, formatting, and error-handling rules. Include one short code snippet that shows the expected style when the repository has one.]

## Testing strategy
[Test framework, test locations, which test levels cover which concerns, and any coverage expectation.]

## Boundaries
- Always: [Actions the agent takes without asking]
- Ask first: [Actions that need approval, such as adding dependencies or changing schemas]
- Never: [Forbidden actions, such as committing secrets]

## Acceptance criteria
- [ ] AC1 [Observable condition a reviewer can check]
- [ ] AC2 [Observable condition a reviewer can check]

## Open decisions
[Unresolved questions that affect the outcome, scope, constraints, or acceptance criteria. Write "None" when the spec is ready.]
```

Guidance:

- Turn vague goals into measurable criteria. For example, "make the page faster" becomes "the page loads in under 2 seconds on the reference machine".
- Mark assumptions you made as assumptions under Open decisions so the user can confirm or correct them.
