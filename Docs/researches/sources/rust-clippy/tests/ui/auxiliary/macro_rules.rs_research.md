# Research: sources/rust-clippy/tests/ui/auxiliary/macro_rules.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; its path and item names target the `auxiliary` scenario.

## Important APIs/Data Structures
functions: `try_err_fn`; macro invocations/definitions: `macro_rules!`, and `panic!`; crate/item attributes include `allow(dead_code)`, `macro_export`, and `rustfmt::skip`.

## Control Flow
macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 1354 bytes across 71 lines.
