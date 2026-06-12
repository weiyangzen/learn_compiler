# Research: sources/rust/tests/ui/contracts/contract-annotation-limitations.rs

## Purpose
This UI test provides contracts feature UI coverage for contract annotation limitations. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn is_valid`, `fn parse_string`, `fn parse`, `fn main`, `struct Stars`, `trait ParseStars`, `impl Stars`.
- Notable attributes/features: `core::contracts::ensures(|ret| ret.is_none_or(Stars::is_valid))`.
- Test expectation surface: `negative UI diagnostics` with 2 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, trait resolution path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![expect(incomplete_features)]`
- `#![feature(contracts)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises parser, feature gating, AST/lowering, and runtime-check machinery for contract attributes.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Contract tests depend on experimental attribute parsing/lowering; feature gate churn can change both acceptance and diagnostics.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 2 marker(s), including ~^ ERROR contract annotations is only supported in functions with bodies; ~^ ERROR contract annotations is only supported in functions with bodies.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
