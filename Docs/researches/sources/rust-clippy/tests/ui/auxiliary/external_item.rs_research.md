# Research: sources/rust-clippy/tests/ui/auxiliary/external_item.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; its path and item names target the `auxiliary` scenario.

## Important APIs/Data Structures
functions: `_foo`, and `_external_foo`; structs: `_ExternalStruct`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 108 bytes across 7 lines.
