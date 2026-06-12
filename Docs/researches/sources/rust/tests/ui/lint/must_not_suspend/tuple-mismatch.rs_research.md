# Research: sources/rust/tests/ui/lint/must_not_suspend/tuple-mismatch.rs

## Purpose
tuple-mismatch.rs is a diagnostic-emitting UI test for must_not_suspend lint coverage. It exercises must_not_suspend using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- crate attributes: #![feature(coroutines, stmt_expr_attributes)]
- declared items: fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `//~^ ERROR mismatched types`, anchoring the lint flow for this test.

## Dependencies
- feature gates: coroutines, stmt_expr_attributes

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- async lowering changes can affect which temporaries are considered live across await

## Test/Build Signals
- Expected diagnostics: ERROR=1
