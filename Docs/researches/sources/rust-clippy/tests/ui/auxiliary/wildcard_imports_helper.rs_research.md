# Research: sources/rust-clippy/tests/ui/auxiliary/wildcard_imports_helper.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; its path and item names target the `auxiliary` scenario.

## Important APIs/Data Structures
functions: `extern_foo`, `extern_bar`, `inner_extern_foo`, `inner_extern_bar`, and `extern_exported`; structs: `ExternA`, `ExternExportedStruct`, `PreludeModAnywhere`, and `ExternPreludeModAnywhere`; enums: `ExternExportedEnum`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 560 bytes across 33 lines.
