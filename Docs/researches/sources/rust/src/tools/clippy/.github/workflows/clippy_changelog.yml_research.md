# Research: sources/rust/src/tools/clippy/.github/workflows/clippy_changelog.yml

## Purpose

This GitHub Actions workflow enforces that Clippy pull requests include a changelog entry. It also provides a conclusion job suitable for merge queue requirements.

## Important APIs and Data Structures

The workflow runs on `merge_group` and selected `pull_request` activity. The `changelog` job checks `github.event.pull_request.body` with `grep -oP`, while `conclusion_changelog` inspects `needs` with `jq`.

## Control Flow

On pull requests, the check fails if the PR body lacks a non-placeholder `changelog:` value. The conclusion job always runs unless canceled and fails if dependent jobs did not succeed.

## Dependencies

It depends on GitHub Actions runners, Bash, GNU grep with Perl regex support, and `jq`. It also depends on the PR template convention that changelog entries are marked with `changelog:`.

## Integration Points

The workflow integrates with Clippy PR review and merge queue readiness by exposing a stable conclusion job. It prevents changes from landing without release-note metadata.

## Risks

The regex is sensitive to PR body formatting and placeholder text. The file as provided contains a trailing `)` in the `PR_BODY` environment expression, which may make the workflow invalid or mis-evaluate the body.

## Test and Build Signals

Signals include workflow syntax validation, failing PRs with missing changelog content, passing PRs with valid changelog entries, and successful conclusion jobs when dependencies pass.
