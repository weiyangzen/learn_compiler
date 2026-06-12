# Research: sources/rust-clippy/.github/workflows/clippy_changelog.yml

## Purpose
Enforces that Clippy pull requests include a changelog entry in the PR body.

## Important APIs/data structures
Runs on `merge_group` and PR open/reopen/synchronize/edit events. The `changelog` job greps `PR_BODY` for `changelog:` content that is not the placeholder. `conclusion_changelog` checks dependency results with `jq`.

## Control flow
For PR events, the check fails if the changelog entry is empty or placeholder-only. The conclusion job always runs unless canceled and verifies all needed jobs succeeded.

## Dependencies
Depends on GitHub Actions, Bash, GNU grep `-P`, `jq`, and the PR template containing a recognizable placeholder.

## Integration points
Protects merge queue requirements by providing a stable conclusion job and ensures release notes can be generated.

## Risks
The file appears to include an extra closing parenthesis in the `PR_BODY` env expression, which may break workflow parsing or env value interpolation. Regex changes in PR templates can create false failures.

## Test/build signals
Signals are workflow syntax validity and successful changelog/conclusion jobs on PRs with non-placeholder changelog text.
