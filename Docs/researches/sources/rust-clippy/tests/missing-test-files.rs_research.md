# Research: sources/rust-clippy/tests/missing-test-files.rs

## Purpose
Scans lint source/test relationships to detect missing UI test coverage files.

## Important APIs/Data Structures
Important items detected: test_missing_tests, explore_directory. These functions and constants form the executable test surface for the repository test suite.

## Control Flow
Control flow is driven by Rust test functions or a test harness main: it prepares paths/env vars, invokes Cargo, rustfmt, ui-test, or filesystem scans, then asserts expected success or consistency.

## Dependencies
Depends on imports such as std::cmp::Ordering, std::ffi::OsStr, std::fs::{self, DirEntry}, std::path::Path; many of these tests also depend on repository layout, generated metadata, and the built Clippy binaries.

## Integration Points
Integrated through `cargo test` or the Clippy test runner. Several tests share helpers from `tests/test_utils` and coordinate with UI fixture directories.

## Risks
Risks include path assumptions, platform-specific command behavior, generated metadata drift, and false failures when rustc diagnostics or UI-test conventions change.

## Test/Build Signals
Signals are direct test pass/fail results from the file, plus broader CI stages that run formatting, UI tests, dogfood, and integration checks.
