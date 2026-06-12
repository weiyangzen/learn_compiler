# Research: sources/rust/tests/ui/custom_test_frameworks/full.rs

## Purpose
This UI test provides custom test framework UI coverage for full. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn name`, `fn run`, `fn _f`, `struct IsFoo`, `struct _S`, `static/const TEST_1`, `static/const TEST_2`, `impl example_runner::Testable for IsFoo`, `impl _S`.
- Notable attributes/features: `test_case`, `test`, `bench`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: match/branching behavior, const/static evaluation path.
- Top-level items and attributes drive the test; diagnostics can be emitted before runtime execution is relevant.

## Dependencies
- `extern crate example_runner`
- `#![feature(custom_test_frameworks)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises custom test harness generation and test runner symbol plumbing.

## Risks
- Cross-crate metadata expectations can break when crate names, auxiliary build modes, or exported item visibility change.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
