# Research: sources/rust-clippy/tests/compile-test.rs

## Purpose
Primary Clippy UI test harness that discovers UI, UI-cargo, UI-toml, and internal tests and wires rustc/ui-test configuration.

## Important APIs/Data Structures
Important items detected: INTERNAL_TEST_DEPENDENCIES, internal_extern_flags, RUN_INTERNAL_TESTS, TestContext, new, base_config, run_ui, run_internal_tests, run_ui_toml, run_ui_cargo. These functions and constants form the executable test surface for the repository test suite.

## Control Flow
Control flow is driven by Rust test functions or a test harness main: it prepares paths/env vars, invokes Cargo, rustfmt, ui-test, or filesystem scans, then asserts expected success or consistency.

## Dependencies
Depends on imports such as askama::Template, askama::filters::Safe, cargo_metadata::Message, cargo_metadata::diagnostic::{Applicability, Diagnostic}, clippy_config::ClippyConfiguration, clippy_lints::declared_lints::LINTS, clippy_lints::deprecated_lints::{DEPRECATED, DEPRECATED_VERSION, RENAMED}, declare_clippy_lint::LintInfo; many of these tests also depend on repository layout, generated metadata, and the built Clippy binaries.

## Integration Points
Integrated through `cargo test` or the Clippy test runner. Several tests share helpers from `tests/test_utils` and coordinate with UI fixture directories.

## Risks
Risks include path assumptions, platform-specific command behavior, generated metadata drift, and false failures when rustc diagnostics or UI-test conventions change.

## Test/Build Signals
Signals are direct test pass/fail results from the file, plus broader CI stages that run formatting, UI tests, dogfood, and integration checks.
