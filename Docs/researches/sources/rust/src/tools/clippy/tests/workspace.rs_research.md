# Research: sources/rust/src/tools/clippy/tests/workspace.rs

## Purpose
Runs integration tests for Clippy workspace behavior, especially module-style lints across path dependencies and `--no-deps` behavior. The source currently has 145 lines and 5204 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Rust test functions invoke `cargo clippy` through `Command`, using `test_utils::CARGO_CLIPPY_PATH` and `IS_RUSTC_TEST_SUITE`; assertions inspect exit status, stdout, and stderr.

## Control Flow
Each test builds a path under `tests/workspace_test`, runs Clippy with targeted arguments, prints command output for debugging, and asserts that diagnostics do or do not appear for workspace members and dependencies.

## Dependencies
Uses `std::process::Command`, path handling, and Clippy test utilities in the same tests directory.

## Integration Points
Part of Clippy integration tests rather than lint implementation; it coordinates fixture crates under `workspace_test`.

## Risks
Path-dependent tests can fail when cargo metadata, workspace layout, or stderr wording changes. Environment differences are handled through `IS_RUSTC_TEST_SUITE` but still affect command construction.

## Test/Build Signals
Run by Rust/Clippy test harnesses as ordinary Rust `#[test]` tests.
