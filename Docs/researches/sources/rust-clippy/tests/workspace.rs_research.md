# Research: sources/rust-clippy/tests/workspace.rs

## Purpose
Integration tests for `cargo clippy` behavior in a workspace with path dependencies and module-style lint fixtures.

## Important APIs/Data Structures
Uses `std::process::Command`, `PathBuf`, `test_utils::{CARGO_CLIPPY_PATH, IS_RUSTC_TEST_SUITE}`, and two test functions for module style and `--no-deps` behavior.

## Control Flow
Tests skip in rustc test suite. They clean selected packages, invoke `cargo clippy` with controlled target dirs and cfg flags, inspect success or failure, and verify Cargo cache behavior after flag changes.

## Dependencies
Depends on the `tests/workspace_test` fixture tree, Cargo, Clippy driver path, environment variables, and stderr text for denied lints.

## Integration Points
Connects workspace fixture crates to Clippy command-line behavior, particularly dependencies in subdirectories and `--no-deps` path dependency filtering.

## Risks
Tests are sensitive to Cargo caching, target-dir state, exact lint messages, and whether they run inside the upstream rustc suite.

## Test/Build Signals
Successful integration run shows module-style packages pass and `path_dep` is linted only when `--no-deps` is absent.
