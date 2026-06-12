# Research: sources/rust-clippy/tests/ui-toml/disallowed_macros/auxiliary/macros.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; its path and item names target the `auxiliary` scenario.

## Important APIs/Data Structures
macro invocations/definitions: `macro_rules!`; crate/item attributes include `macro_export`, and `repr(C)`.

## Control Flow
macro definitions or expansions create syntax that the lint must inspect after expansion.

## Dependencies
depends mainly on the Rust standard library and the compile-test harness.

## Integration Points
runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 542 bytes across 47 lines.
