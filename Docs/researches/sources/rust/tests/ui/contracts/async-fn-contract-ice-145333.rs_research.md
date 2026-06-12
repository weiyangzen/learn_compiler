# Research: sources/rust/tests/ui/contracts/async-fn-contract-ice-145333.rs

## Purpose
This UI test provides contracts feature UI coverage for async fn contract ice 145333. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn _always_true`.
- Notable attributes/features: `core::contracts::ensures(|ret| *ret)`.
- Test expectation surface: `negative UI diagnostics` with 1 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: async/await path.
- Top-level items and attributes drive the test; diagnostics can be emitted before runtime execution is relevant.

## Dependencies
- `#![expect(incomplete_features)]`
- `#![feature(contracts)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises parser, feature gating, AST/lowering, and runtime-check machinery for contract attributes.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Coroutine lowering is sensitive to generator witness layout, drop tracking, resume types, and feature-gate changes.
- Contract tests depend on experimental attribute parsing/lowering; feature gate churn can change both acceptance and diagnostics.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 1 marker(s), including ~^ ERROR contract annotations are not yet supported on async or gen functions.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
