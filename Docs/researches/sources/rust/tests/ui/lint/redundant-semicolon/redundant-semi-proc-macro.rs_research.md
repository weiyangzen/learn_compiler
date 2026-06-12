# Research: sources/rust/tests/ui/lint/redundant-semicolon/redundant-semi-proc-macro.rs

## Purpose
redundant-semi-proc-macro.rs is a diagnostic-emitting UI test for redundant semicolon lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: redundant_semicolons
- crate attributes: #![deny(redundant_semicolons)]
- item attributes: #[should_preserve_spans]
- referenced APIs/types: extern
- declared items: extern crate redundant_semi_proc_macro, use redundant_semi_proc_macro, fn span_preservation, fn main

## Control Flow
- Source-level flow centers on match arm evaluation, looping/control-flow constructs.
- Key declarations encountered by the compiler include extern crate redundant_semi_proc_macro, use redundant_semi_proc_macro, fn span_preservation, fn main.
- The first diagnostic expectation is `let tst = 123;; //~ ERROR unnecessary trailing semicolon`, anchoring the lint flow for this test.

## Dependencies
- imports: use redundant_semi_proc_macro::should_preserve_spans
- extern crates/items: extern crate redundant_semi_proc_macro

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- macro expansion hygiene can change whether lints are attributed to call sites or definitions

## Test/Build Signals
- UI directives: //@ proc-macro: redundant-semi-proc-macro-def.rs
- Expected diagnostics: ERROR=2
