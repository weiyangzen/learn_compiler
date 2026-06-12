# Research: sources/rust-clippy/tests/workspace_test/path_dep/src/lib.rs

## Purpose
Library fixture that produces a denied lint only when a feature cfg is enabled.

## Important APIs/Data Structures
Uses `#![deny(clippy::empty_loop)]` and feature-gated `lint_me` with `loop {}`.

## Control Flow
When `primary_package_test` is enabled and dependencies are linted, the empty loop triggers failure.

## Dependencies
Depends on Clippy `empty_loop` and Cargo feature cfg propagation.

## Integration Points
Acts as the path dependency proving `--no-deps` skips dependency linting.

## Risks
If the function is compiled without the feature, the intended failure disappears.

## Test/Build Signals
Integration test expects failure without `--no-deps` and success with it.
