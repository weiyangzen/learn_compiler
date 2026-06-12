# Research: sources/rust/tests/ui/contracts/incomplete-feature.rs

## Purpose
This UI test provides contracts feature UI coverage for incomplete feature. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn foo`, `fn main`.
- Notable attributes/features: `requires(true)`.
- Test expectation surface: `negative UI diagnostics` with 1 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `extern crate core`
- `use core::contracts::requires`
- `#![warn(incomplete_features)]`
- `#![feature(contracts)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises parser, feature gating, AST/lowering, and runtime-check machinery for contract attributes.

## Risks
- Diagnostic text is part of the contract; changes in spans, wording, or suggestion ordering can require `.stderr` updates.
- Cross-crate metadata expectations can break when crate names, auxiliary build modes, or exported item visibility change.
- Contract tests depend on experimental attribute parsing/lowering; feature gate churn can change both acceptance and diagnostics.

## Test/build signals
- Expected mode: negative UI diagnostics.
- Inline diagnostic annotations: 1 marker(s), including ~^ WARN the feature \`contracts\` is incomplete and may not be safe to use and/or cause compiler crashes [incomplete_features].
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
