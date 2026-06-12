# Research: sources/rust/tests/ui/lint/lint-output-format-2.rs

## Purpose
lint-output-format-2.rs is a check-pass UI test for Rust UI lint coverage. It exercises deprecated, check_pass behavior, auxiliary crate interaction using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- crate attributes: #![feature(unstable_test_feature)]
- referenced APIs/types: extern
- declared items: extern crate lint_output_format, use lint_output_format, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include extern crate lint_output_format, use lint_output_format, fn main.
- The first diagnostic expectation is `//~^ WARNING use of deprecated function \`lint_output_format::foo\`: text`, anchoring the lint flow for this test.

## Dependencies
- imports: use lint_output_format::{foo, bar}
- extern crates/items: extern crate lint_output_format
- feature gates: unstable_test_feature
- aux-build: lint_output_format.rs

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Uses an auxiliary crate declared in the source directives, so the test also covers cross-crate lint behavior.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- stability and deprecation diagnostics are sensitive to feature-gate state

## Test/Build Signals
- UI directives: //@ aux-build:lint_output_format.rs; //@ check-pass
- Expected diagnostics: WARNING=2
