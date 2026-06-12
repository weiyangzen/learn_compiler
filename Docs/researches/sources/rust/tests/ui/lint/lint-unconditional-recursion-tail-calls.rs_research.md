# Research: sources/rust/tests/ui/lint/lint-unconditional-recursion-tail-calls.rs

## Purpose
lint-unconditional-recursion-tail-calls.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unconditional_recursion using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: incomplete_features, dead_code, unconditional_recursion
- crate attributes: #![allow(incomplete_features, dead_code)], #![deny(unconditional_recursion)] //~ note: the lint level is defined here, #![feature(explicit_tail_calls)]
- declared items: fn f, fn g, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn f, fn g, fn main.
- The first diagnostic expectation is `#![deny(unconditional_recursion)] //~ note: the lint level is defined here`, anchoring the lint flow for this test.

## Dependencies
- feature gates: explicit_tail_calls

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: 4 annotated lines
