# Research: sources/rust/tests/ui/contracts/contract-attributes-nest.rs

## Purpose
This UI test provides contracts feature UI coverage for contract attributes nest. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn nest`, `fn main`, `struct Baz`, `static/const BAZ_PASS_PRE_POST`, `static/const BAZ_FAIL_POST`, `static/const BAZ_FAIL_PRE`.
- Notable attributes/features: `core::contracts::requires(x.baz > 0)`, `core::contracts::ensures(|ret| *ret > 100)`, `cfg(any(unchk_fail_post, chk_fail_post))`, `cfg(any(unchk_fail_pre, chk_fail_pre))`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `#![expect(incomplete_features)]`
- `#![feature(contracts)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises parser, feature gating, AST/lowering, and runtime-check machinery for contract attributes.

## Risks
- Contract tests depend on experimental attribute parsing/lowering; feature gate churn can change both acceptance and diagnostics.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
