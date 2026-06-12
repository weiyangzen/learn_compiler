# Research: sources/rustfmt/check_diff/tests/git.rs

## Purpose
Tests that `clone_git_repo` can clone a real repository into a temporary destination.

## Important APIs/data structures
Uses `check_diff::clone_git_repo`, `tempfile::Builder`, and a hard-coded `https://github.com/rust-lang/rustfmt.git` URL.

## Control flow
`clone_repo_test` creates an empty temp directory, clones rustfmt into it, asserts the result is `Ok`, then checks that `.git` exists.

## Dependencies
Requires git, network access, GitHub availability, and access to the rustfmt repository. Uses `tempfile` for isolation.

## Integration points
Validates the git clone helper used by both rustfmt compilation and comparison repository cloning in the `check_diff` library.

## Risks
This is an integration test with external network dependency, so failures can be environmental rather than code regressions. It only checks clone success and `.git` existence, not depth, branch state, or stderr details.

## Test/build signals
Passing confirms the current environment can execute `git clone --depth 1` against GitHub through the helper.
