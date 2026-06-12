# Research: sources/rust/tests/ui/contracts/contract-attributes-generics.rs

## Purpose
This UI test provides contracts feature UI coverage for contract attributes generics. It is structured as UI compile behavior with implicit expectation file, so its value is in preserving the compiler behavior, diagnostics, or runtime result encoded by the source and its test directives.

## Important APIs/data structures
- Declared items: `fn decrement`, `fn stars_unchecked`, `fn main`, `fn check_stars`, `fn check_decrement`, `struct Capped`.
- Notable attributes/features: `core::contracts::requires(val > 0u8.into())`, `core::contracts::ensures(|ret| *ret > 0u8.into())`, `allow(dead_code)`, `allow(unused_braces)`, `core::contracts::requires(num <= 5)`, `cfg(any(unchk_pass, chk_const_fail))`, `cfg(any(unchk_pass, chk_fail_pre))`, `cfg(any(unchk_pass, chk_fail_post))`.
- Test expectation surface: `UI compile behavior with implicit expectation file` with 0 inline diagnostic marker(s).

## Control flow
- Relevant execution/checking paths: `main` entry point, match/branching behavior, unsafe operation path, trait resolution path, const/static evaluation path.
- `main` is the local entry point used by run-pass tests or as a compact context for compile-time diagnostics.

## Dependencies
- `use std::ops::Sub`
- `#![expect(incomplete_features)]`
- `#![feature(contracts)]`

## Integration points
- Runs as an individual Rust UI test source under the compiler test suite.
- Exercises parser, feature gating, AST/lowering, and runtime-check machinery for contract attributes.

## Risks
- Unsafe, lang-item, or raw memory constructs make this sensitive to validity, layout, and CTFE rule changes.
- Contract tests depend on experimental attribute parsing/lowering; feature gate churn can change both acceptance and diagnostics.

## Test/build signals
- Expected mode: UI compile behavior with implicit expectation file.
- No inline `//~` diagnostic markers were detected in the source body.
- Primary build signal is the Rust UI test harness compiling this file and comparing generated output with checked-in expectations.
