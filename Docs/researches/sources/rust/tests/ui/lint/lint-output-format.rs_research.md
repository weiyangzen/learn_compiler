# Research: sources/rust/tests/ui/lint/lint-output-format.rs

## Purpose
lint-output-format.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused, deprecated, command-line lint levels, auxiliary crate interaction using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: deprecated, unused_features
- crate attributes: #![allow(deprecated)]
- referenced APIs/types: extern
- declared items: extern crate lint_output_format, use lint_output_format, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include extern crate lint_output_format, use lint_output_format, fn main.
- The first diagnostic expectation is `extern crate lint_output_format; //~ ERROR use of unstable library feature`, anchoring the lint flow for this test.

## Dependencies
- imports: use lint_output_format::{foo, bar}; //~ ERROR use of unstable library feature
- extern crates/items: extern crate lint_output_format; //~ ERROR use of unstable library feature
- aux-build: lint_output_format.rs

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Uses an auxiliary crate declared in the source directives, so the test also covers cross-crate lint behavior.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes
- stability and deprecation diagnostics are sensitive to feature-gate state

## Test/Build Signals
- UI directives: //@ compile-flags: -F unused_features; //@ aux-build:lint_output_format.rs
- Compile flags/lint switches observed: unused_features
- Expected diagnostics: ERROR=4
