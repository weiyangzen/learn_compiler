# Research: sources/rust-clippy/tests/ui/auxiliary/macro_use_helper.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; its path and item names target the `auxiliary` scenario.

## Important APIs/Data Structures
structs: `Tardis`; macro invocations/definitions: `macro_rules!`; crate/item attributes include `macro_export`, and `allow(dead_code)`.

## Control Flow
macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
extern crates `macro_rules`.

## Integration Points
compile-test directives are embedded, including `//@aux-build:macro_rules.rs`; compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 1000 bytes across 61 lines.
