# Research: sources/rust-clippy/util/fetch_prs_between.sh

## Purpose
Utility to list merged PRs between two commits for changelog preparation.

## Important APIs/Data Structures
Uses `git log`, `rg`, `cut`, `git show`, GitHub CLI `gh pr view`, `gh api`, and shell string processing.

## Control Flow
Iterates first-parent merge commits in a range, extracts PR numbers, skips commits with `changelog: none`, prints URLs and messages, then builds a GitHub search link for the merged PR interval.

## Dependencies
Depends on Bash, ripgrep, Git, authenticated GitHub CLI, and merge commit messages containing PR numbers.

## Integration Points
Supports Clippy release/changelog workflow by bridging git history and GitHub PR metadata.

## Risks
Missing PR number extraction, absent `gh` auth, or nonstandard merge messages can produce empty IDs or bad date ranges.

## Test/Build Signals
Output is a sequence of PR URLs/messages plus a final aggregate GitHub PR search link.
