# Research: sources/rust-clippy/tests/ui-toml/nonstandard_macro_braces/auxiliary/proc_macro_derive.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; its path and item names target the `auxiliary` scenario.

## Important APIs/Data Structures
functions: `derive`, `_f`, `foo_bar`, and `issue_7422`; macro invocations/definitions: `vec!`, and `eprintln!`; crate/item attributes include `proc_macro_derive(DeriveSomething)`, and `proc_macro`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
uses `proc_macro::TokenStream`; extern crates `proc_macro`.

## Integration Points
runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 317 bytes across 13 lines.
