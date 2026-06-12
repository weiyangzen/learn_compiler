# Research: sources/rust/.github/workflows/post-merge.yml

## Purpose
Post-merge analysis workflow that comments test outcome differences on the merged PR after changes land on `main`.

## Important APIs/Data Structures
Uses `actions/checkout`, GitHub CLI, git rev-list, `src/ci/citool` cargo run, and PR comments.

## Control Flow
After a push to `main`, the job waits briefly, finds the parent bors merge commit and PR for the current SHA, runs `citool post-merge-report`, writes a details block plus report, and comments on the PR.

## Dependencies
Depends on rust-lang/rust repository, PR lookup by SHA, bors merge commit authors, Cargo building citool, and pull-request write permission.

## Integration Points
Connects CI metrics/test analysis back to PR discussion after merge.

## Risks
PR lookup can fail during propagation delays, bors author matching can miss parent commits, and citool failures block the comment.

## Test/Build Signals
Successful workflow posts a comment containing the post-merge report on the merged PR.
