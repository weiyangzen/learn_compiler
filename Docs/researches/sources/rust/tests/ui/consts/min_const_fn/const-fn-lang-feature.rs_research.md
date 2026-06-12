# Research: sources/rust/tests/ui/consts/min_const_fn/const-fn-lang-feature.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `const-fn-lang-feature` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 20 lines and item counts of const: 1, fn: 3.

## Important APIs/data structures
- declares function `my_fun`
- declares function `my_fun2`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility

## Dependencies
- crate/item attribute `#[feature(staged_api, abi_unadjusted)]`
- crate/item attribute `#[stable(feature = "rust_test", since = "1.0.0")]`
- crate/item attribute `#[unstable(feature = "abi_unadjusted", issue = "42")]`
- crate/item attribute `#[rustc_const_unstable(feature = "abi_unadjusted", issue = "42")]`
- compiletest directive `check-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `check-pass`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
