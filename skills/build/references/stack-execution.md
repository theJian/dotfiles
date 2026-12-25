# Executing a PR plan

## Match the plan to Git

- Validate the `## PR stack` section against the `cook` skill’s `references/plan-template.md` before writing. Require a known local base, unique IDs and valid branch names distinct from the base, and a linear chain starting at Base. The concatenated task lists must equal the ordered implementation IDs exactly. Checkpoints stay in checklist order outside the lists.
- For multiple PRs, use the `gh-stack` skill for operations and recovery. Run `gh stack view --json` and inspect local refs. Exit 2 means the current branch is outside a stack. If planned branches already exist, inspect their history and stack membership before resuming. Never let `init` adopt a name collision. For one PR use ordinary Git and GitHub CLI.
- Resume only when the trunk and existing layers match a prefix of the plan. Compare parent-to-child commits and diffs with checked tasks and the checklist order. A newly created empty layer is valid. If a verified task was committed just before interruption, confirm its scope and rerun its checks before marking it complete. Never duplicate a commit. Stop on ambiguous ownership, unrelated commits, missing completed work or conflicting stack state. Report the mismatch.
- Preserve local planning files across branch switches. If a switch or rebase would overwrite them or is blocked by local edits, stop and report the affected paths. Never stash, discard or commit them to proceed.

## Work bottom to top

1. Before the first edit, create the first layer with `gh stack init --base <base> <branch>`. For a single PR use `git switch -c <branch> <base>`. On resume switch to the existing owner of the next task, or the preceding layer for a pending checkpoint.
2. Follow the task and checkpoint rules in SKILL.md. At each boundary confirm the parent is an ancestor, inspect `git diff <parent>...<branch>` and the commits, and verify the planned outcome using the layer's checks. Exclude planning files and unrelated work. Run intervening checkpoints before creating the next layer with `gh stack add <branch>` from its verified parent.
3. For a correction, return to the owning layer, verify the fix, then run `gh stack rebase --upstack --no-trunk` if descendants exist. Recheck affected layers and checkpoints, refresh commit hashes and return to the active layer. Keep the final integrated verification on the top branch. Avoid `gh stack sync` during local execution because it can push.

If untracked planning files alone block a clean-worktree check, verify their paths are absent from all affected revisions. For the rebase process only, set `core.excludesFile` through Git’s environment config to a temporary copy of the effective global excludes with exact root-anchored planning paths appended. Verify the files remain unchanged afterward. Never hide tracked edits or change persistent ignore rules.

## Publish only with `/build pr`

Require the complete plan, a passing final checkpoint on the current top commit and a verified chain with no extra layers or pending rebases. For a later submission of an already completed plan, recheck the diffs and rerun final verification without new commits. Never publish a partial or blocked build.

Confirm the target repository, remote, existing remote heads and open PRs. Stop on conflicting remote changes, mismatched bases or unrelated PRs. Follow the repository's PR template. Derive each title and body from its outcome, review focus, relevant acceptance criteria, dependency and actual check results. Keep private planning files local.

- Multiple PRs — use `gh stack submit --auto` with the remote selected per `gh-stack`. Inspect `gh stack view --json` and apply the prepared titles and bodies to newly generated drafts with `gh pr edit`. Preserve stack navigation and existing reviewer or author edits.
- Single PR — push only the planned branch, then use `gh pr create --draft` with explicit base, head, title and body if no matching PR exists. Reuse an existing matching PR.

Verify each PR's URL, head, base and draft state. Preserve existing readiness. If publication fails, inspect remote branches and PRs before retrying. Report partial results and resume only missing operations. Never force-push or replace an unavailable stack with independent PRs as a fallback.
