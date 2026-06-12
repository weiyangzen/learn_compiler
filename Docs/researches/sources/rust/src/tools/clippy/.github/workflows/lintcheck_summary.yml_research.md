# Research: sources/rust/src/tools/clippy/.github/workflows/lintcheck_summary.yml

## Purpose

This workflow posts or updates pull request comments summarizing lintcheck changes. It runs in the Clippy repository context after the untrusted lintcheck workflow completes successfully.

## Important APIs and Data Structures

The workflow uses `workflow_run`, `pull-requests: write`, `actions/download-artifact`, `actions/github-script`, `summary.json`, `pr.txt`, and `gh pr comment`. The JavaScript validates lint names and integer counts before rendering a markdown table.

## Control Flow

After a successful `Lintcheck` workflow run, it downloads the `summary` artifact into `untrusted`, parses and validates JSON rows, constructs `summary.md` for changed lints, exports the PR number, then creates or edits the last PR comment. If no valid summary exists, it updates a no-change comment when possible.

## Dependencies

It depends on GitHub Actions workflow_run semantics, artifact availability by run ID, GitHub Script with Node APIs, the GitHub CLI, and `github.token` permissions.

## Integration Points

This workflow consumes artifacts from `lintcheck.yml` and comments on PRs, including fork-originating PRs, while avoiding checkout or execution of untrusted code.

## Risks

The workflow is security-sensitive because it runs with write permission after an untrusted workflow. The explicit validation of names and counts is the main guardrail; expanding the summary schema would require matching validation.

## Test and Build Signals

Signals include successful artifact download, valid summary parsing, correctly formatted PR comments, no arbitrary markdown injection from untrusted artifacts, and graceful no-change behavior.
