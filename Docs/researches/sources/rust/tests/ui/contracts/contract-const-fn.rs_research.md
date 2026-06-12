# Research: sources/rust/tests/ui/contracts/contract-const-fn.rs

## Purpose
This UI test provides contracts feature UI coverage for contract const fn. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn less_than_100`, `fn always_true`, `fn broken_sum`, `fn main`, `static/const fn`, `static/const ZERO`, `static/const TWO_HUNDRED`.
- Notable attributes/features: `requires(x < 100)`, `ensures(|ret| *ret)`, `ensures(move |ret: &u32| *ret > x)`, `cfg(runtime_fail_post)`, `cfg(runtime_fail_pre)`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `extern crate core`
- `use core::contracts::*`
- `#![expect(incomplete_features)]`
- `#![feature(contracts)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises parser, feature gating, AST/lowering, and runtime-check machinery for contract attributes.

## Risks
- Cross-crate metadata expectations can break when crate names, auxiliary build modes, or exported item visibility change.
- Contract tests depend on experimental attribute parsing/lowering; feature gate churn can change both acceptance and diagnostics.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
