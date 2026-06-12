# Research: sources/rust-clippy/tests/symbols-used.rs

## Purpose
Checks that generated/internal symbol declarations are still referenced in source code.

## Important APIs/Data Structures
Important items detected: SYM_FILE, all_symbols_are_used. These functions and constants form the executable test surface for the repository test suite.

## Control Flow
Control flow is driven by Rust test functions or a test harness main: it prepares paths/env vars, invokes Cargo, rustfmt, ui-test, or filesystem scans, then asserts expected success or consistency.

## Dependencies
Depends on imports such as std::collections::HashSet, std::ffi::OsStr, std::fs, regex::Regex, walkdir::{DirEntry, WalkDir}; many of these tests also depend on repository layout, generated metadata, and the built Clippy binaries.

## Integration Points
Integrated through `cargo test` or the Clippy test runner. Several tests share helpers from `tests/test_utils` and coordinate with UI fixture directories.

## Risks
Risks include path assumptions, platform-specific command behavior, generated metadata drift, and false failures when rustc diagnostics or UI-test conventions change.

## Test/Build Signals
Signals are direct test pass/fail results from the file, plus broader CI stages that run formatting, UI tests, dogfood, and integration checks.
