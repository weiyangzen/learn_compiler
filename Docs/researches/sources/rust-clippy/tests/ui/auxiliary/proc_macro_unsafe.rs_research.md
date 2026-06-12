# Research: sources/rust-clippy/tests/ui/auxiliary/proc_macro_unsafe.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; its path and item names target the `auxiliary` scenario.

## Important APIs/Data Structures
functions: `unsafe_block`; crate/item attributes include `proc_macro`.

## Control Flow
control flow is minimal; compile-test value comes from declarations and static analysis-visible syntax.

## Dependencies
uses `proc_macro::{Delimiter, Group, Ident, TokenStream, TokenTree}`; extern crates `proc_macro`.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 444 bytes across 13 lines.
