# Research: sources/rust/tests/ui/contracts/disallow-contract-annotation-on-non-fn.rs

## Purpose
This UI test provides contracts feature UI coverage for disallow contract annotation on non fn. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn new`, `fn from`, `fn build`, `fn main`, `struct Dummy`, `trait DummyBuilder`, `type NewDummy`, `static/const MAX_VAL`, `static/const NEW_DUMMY_FN`, `impl Dummy`, `impl From<usize> for Dummy`.
- Notable attributes/features: `core::contracts::requires(true)`, `core::contracts::ensures(|v| v == 100)`, `core::contracts::ensures(|ret| ret.0 == v)`, `core::contracts::ensures(|dummy| dummy.0 > 0)`.
- Test expectation surface: `negative UI diagnostics` with 7 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, trait resolution path, const/static evaluation path.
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
- Inline diagnostic annotations: 7 marker(s), including ~^ ERROR contract annotations can only be used on functions; ~^ ERROR contract annotations can only be used on functions; ~^ ERROR contract annotations is only supported in functions with bodies; ~^ ERROR contract annotations is only supported in functions with bodies.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
