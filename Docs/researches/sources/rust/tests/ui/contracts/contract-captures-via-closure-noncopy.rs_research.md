# Research: sources/rust/tests/ui/contracts/contract-captures-via-closure-noncopy.rs

## Purpose
This UI test provides contracts feature UI coverage for contract captures via closure noncopy. It is structured as negative UI diagnostics, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn doubler`, `fn main`, `struct Baz`.
- Notable attributes/features: `track_caller`, `core::contracts::requires(x.baz > 0)`, `core::contracts::ensures({let old = x; move |ret:&Baz| ret.baz == old.baz*2 })`.
- Test expectation surface: `negative UI diagnostics` with 1 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, trait resolution path.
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
- Inline diagnostic annotations: 1 marker(s), including ~^^^ ERROR trait bound \`Baz: Copy\` is not satisfied.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
