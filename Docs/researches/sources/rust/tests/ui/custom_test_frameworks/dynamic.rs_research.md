# Research: sources/rust/tests/ui/custom_test_frameworks/dynamic.rs

## Purpose
This UI test provides custom test framework UI coverage for dynamic. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn name`, `fn subtests`, `fn run`, `struct AllFoo`, `struct IsFoo`, `static/const TEST_2`, `impl dynamic_runner::Testable for AllFoo`, `impl dynamic_runner::Testable for IsFoo`.
- Notable attributes/features: `test_case`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: match/branching behavior, trait resolution path, const/static evaluation path.
- Top-level items and attributes drive the test; diagnostics can be emitted before runtime execution is relevant.

## Dependencies
- `extern crate dynamic_runner`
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
