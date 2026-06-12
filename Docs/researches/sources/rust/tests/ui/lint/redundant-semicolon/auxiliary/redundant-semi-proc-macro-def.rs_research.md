# Research: sources/rust/tests/ui/lint/redundant-semicolon/auxiliary/redundant-semi-proc-macro-def.rs

## Purpose
redundant-semi-proc-macro-def.rs is a check/pass-style UI test for redundant semicolon lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- crate attributes: #![crate_name="redundant_semi_proc_macro"]
- item attributes: #[proc_macro_attribute]
- referenced APIs/types: extern
- declared items: extern crate proc_macro, use proc_macro, fn should_preserve_spans

## Control Flow
- Source-level flow centers on macro expansion.
- Key declarations encountered by the compiler include extern crate proc_macro, use proc_macro, fn should_preserve_spans.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- imports: use proc_macro::TokenStream
- extern crates/items: extern crate proc_macro

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.

## Risks
- macro expansion hygiene can change whether lints are attributed to call sites or definitions

## Test/Build Signals
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
