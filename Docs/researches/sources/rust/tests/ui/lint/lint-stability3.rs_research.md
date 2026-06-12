# Research: sources/rust/tests/ui/lint/lint-stability3.rs

## Purpose
lint-stability3.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises warnings, deprecated, auxiliary crate interaction using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: deprecated, warnings
- crate attributes: #![deny(deprecated)], #![allow(warnings)]
- item attributes: #[macro_use]
- referenced APIs/types: extern
- declared items: extern crate lint_stability, use lint_stability, fn main

## Control Flow
- Source-level flow centers on macro expansion.
- Key declarations encountered by the compiler include extern crate lint_stability, use lint_stability, fn main.
- The first diagnostic expectation is `//~^ ERROR use of deprecated function \`lint_stability::deprecated_text\`: text`, anchoring the lint flow for this test.

## Dependencies
- imports: use lint_stability::*
- extern crates/items: extern crate lint_stability
- aux-build: lint_stability.rs

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Uses an auxiliary crate declared in the source directives, so the test also covers cross-crate lint behavior.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- stability and deprecation diagnostics are sensitive to feature-gate state

## Test/Build Signals
- UI directives: //@ aux-build:lint_stability.rs
- Expected diagnostics: ERROR=1
