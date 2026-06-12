# Research: sources/rust/src/tools/clippy/tests/versioncheck.rs

## Purpose
Contains unit tests that enforce Clippy crate versions and host compiler expectations against the Rust tree. The source currently has 104 lines and 3480 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Test functions read Cargo manifests and rustc version strings, compare major/minor compatibility, and panic with detailed parse failures when invariants break.

## Control Flow
The tests run under Rust/Clippy test harnesses, read local files through `std::fs`, parse versions, and assert synchronized version metadata.

## Dependencies
Uses `std::process::Command`, path handling, and Clippy test utilities in the same tests directory.

## Integration Points
Part of Clippy integration tests rather than lint implementation; it coordinates fixture crates under `workspace_test`.

## Risks
Path-dependent tests can fail when cargo metadata, workspace layout, or stderr wording changes. Environment differences are handled through `IS_RUSTC_TEST_SUITE` but still affect command construction.

## Test/Build Signals
Run by Rust/Clippy test harnesses as ordinary Rust `#[test]` tests.
