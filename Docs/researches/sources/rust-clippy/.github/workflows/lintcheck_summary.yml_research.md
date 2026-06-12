# Research: sources/rust-clippy/.github/workflows/lintcheck_summary.yml

## Purpose
Posts or updates a PR comment summarizing lintcheck changes from the separate lintcheck workflow.

## Important APIs/data structures
Triggers on completed `workflow_run` for `Lintcheck`, with `pull-requests: write`. The GitHub Script step validates `summary.json` rows using strict lint-name and integer checks before writing `summary.md`; the final step uses `gh pr comment`.

## Control flow
On successful lintcheck workflow completion, it downloads the `summary` artifact, parses `pr.txt`, validates untrusted JSON, builds a markdown table linking to the workflow run, and creates or edits a PR comment. If there are no changes, it updates/removes the previous style of comment by posting a no-changes body when possible.

## Dependencies
Depends on GitHub artifact download, `actions/github-script`, Node `fs`/`assert`, GitHub CLI, and carefully scoped token permissions.

## Integration points
Complements `lintcheck.yml` by surfacing the diff to PR discussions, including forked PRs where direct workflow permissions are limited.

## Risks
This workflow handles untrusted artifacts, so validation is critical. It deliberately avoids checkout and untrusted expression interpolation; future edits must preserve that boundary.

## Test/build signals
Signals are successful artifact parsing, generated `summary.md` for valid changes, and created/updated PR comment.
