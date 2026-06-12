# Research: sources/rust/tests/ui/custom_test_frameworks/mismatch.rs

## Purpose
This UI test provides custom test framework UI coverage for mismatch. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn wrong_kind`.
- Notable attributes/features: `test`.
- Test expectation surface: `negative UI diagnostics` with 1 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: trait resolution path.
- Top-level items and attributes drive the test; diagnostics can be emitted before runtime execution is relevant.

## Dependencies
- `extern crate example_runner`
- `#![feature(custom_test_frameworks)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises custom test harness generation and test runner symbol plumbing.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Cross-crate metadata expectations can break when crate names, auxiliary build modes, or exported item visibility change.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 1 marker(s), including ~^ ERROR trait bound \`TestDescAndFn: Testable\` is not satisfied.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
