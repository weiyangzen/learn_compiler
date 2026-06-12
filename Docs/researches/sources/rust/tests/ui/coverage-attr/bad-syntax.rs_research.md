# Research: sources/rust/tests/ui/coverage-attr/bad-syntax.rs

## Purpose
This UI test provides coverage attribute UI coverage for bad syntax. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn multiple_consistent`, `fn multiple_inconsistent`, `fn bare_word`, `fn key_value`, `fn list_empty`, `fn list_consistent`, `fn list_inconsistent`, `fn bogus_word`, `fn bogus_word_before`, `fn bogus_word_after`, `fn comma_after`, `fn comma_before`, `fn main`.
- Notable attributes/features: `coverage(..)`, `coverage(off)`, `coverage(on)`, `coverage`, `coverage = true`, `coverage()`, `coverage(off, off)`, `coverage(off, on)`, `coverage(bogus)`, `coverage(bogus, off)`.
- Test expectation surface: `negative UI diagnostics` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![feature(coverage_attribute)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.

## Risks
- Coverage-attribute tests are tightly coupled to parser/lint diagnostics and allowed-position rules.

## Test/build signals
- Expected mode: negative UI diagnostics.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
