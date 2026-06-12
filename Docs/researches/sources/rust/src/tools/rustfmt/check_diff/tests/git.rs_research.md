# Research: sources/rust/src/tools/rustfmt/check_diff/tests/git.rs

## Purpose
This integration test validates that `clone_git_repo` can clone the rustfmt repository into a temporary directory.

## Important APIs/Data Structures
The test imports `clone_git_repo` and `tempfile::Builder`. It uses the URL `https://github.com/rust-lang/rustfmt.git` and checks for a `.git` directory after cloning.

## Control Flow
`clone_repo_test` creates an empty temp directory, calls the clone helper, asserts success, then asserts that `dest_path/.git` exists.

## Dependencies
It depends on git being installed, network access to GitHub, and the target repository being available. The clone helper itself sets `GIT_TERMINAL_PROMPT=0` and performs a quiet depth-one clone.

## Integration Points
This directly covers the clone step used by both `compile_rustfmt` and `clone_repositories_for_diff_check`.

## Risks
The test is network-dependent and can fail due to connectivity, rate limits, DNS, or GitHub availability rather than code defects. It validates success only through `.git` existence, not branch contents.

## Test/Build Signals
Passing `cargo test` in `check_diff` confirms the environment can perform the required git clone operation. Offline CI would need to skip or isolate this test.
