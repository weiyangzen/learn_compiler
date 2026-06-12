# Research: sources/rust/tests/ui/coverage-attr/bad-attr-ice.rs

## Purpose
This UI test provides coverage attribute UI coverage for bad attr ice. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn main`.
- Notable attributes/features: `coverage(..)`, `coverage`.
- Test expectation surface: `negative UI diagnostics` with 2 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![cfg_attr(feat, feature(coverage_attribute))]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coverage-attribute tests are tightly coupled to parser/lint diagnostics and allowed-position rules.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Harness directives: [nofeat]~| ERROR the \`#[coverage]\` attribute is an experimental feature.
- Inline diagnostic annotations: 2 marker(s), including ~^ ERROR malformed \`coverage\` attribute input; [nofeat]~| ERROR the \`#[coverage]\` attribute is an experimental feature.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
