# Research: sources/rust-clippy/tests/workspace_test/build.rs

## Purpose
Build script fixture that intentionally violates `clippy::print_stdout`.

## Important APIs/Data Structures
Uses crate-level `deny(clippy::print_stdout)` and calls `println!` and `print!` in `main`.

## Control Flow
Cargo runs the build script before building the root package; denied lint demonstrates build-script linting behavior.

## Dependencies
Depends on Cargo build-script execution and Clippy linting build scripts.

## Integration Points
Supports workspace tests involving lint propagation in package builds.

## Risks
If lint behavior for build scripts changes, this fixture may begin failing unexpectedly.

## Test/Build Signals
The denied lint should be surfaced when this package is linted.
