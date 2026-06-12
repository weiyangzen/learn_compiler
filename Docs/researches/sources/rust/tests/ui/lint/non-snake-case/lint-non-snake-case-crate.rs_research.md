# Research: sources/rust/tests/ui/lint/non-snake-case/lint-non-snake-case-crate.rs

## Purpose
lint-non-snake-case-crate.rs is a check-pass UI test for non_snake_case lint coverage. It exercises non_snake_case, check_pass behavior, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_snake_case
- crate attributes: #![crate_name = "NonSnakeCase"], #![deny(non_snake_case)]
- declared items: fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn main.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Crate/item lint attributes provide the primary integration point with rustc lint-level resolution.

## Risks
- command-line lint caps/levels must stay aligned with crate attributes
- macro expansion hygiene can change whether lints are attributed to call sites or definitions

## Test/Build Signals
- UI directives: //@ revisions: bin_ cdylib_ dylib_ lib_ proc_macro_ rlib_ staticlib_; //@[bin_] compile-flags: --crate-type=bin; //@[bin_] check-pass; //@[cdylib_] compile-flags: --crate-type=cdylib; //@[cdylib_] needs-dynamic-linking; //@[cdylib_] needs-crate-type: cdylib; //@[dylib_] compile-flags: --crate-type=dylib; //@[dylib_] needs-dynamic-linking; plus 9 more
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
- Revisioned test; outcomes may differ across named configurations.
