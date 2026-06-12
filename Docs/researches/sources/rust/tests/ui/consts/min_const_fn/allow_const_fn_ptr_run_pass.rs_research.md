# Research: sources/rust/tests/ui/consts/min_const_fn/allow_const_fn_ptr_run_pass.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `allow_const_fn_ptr_run_pass` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 17 lines and item counts of const: 1, fn: 3.

## Important APIs/data structures
- declares constant `FN`
- declares function `takes_fn_ptr`
- declares function `gives_fn_ptr`
- declares function `main`

## Control flow
- short-circuit boolean evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[feature(rustc_attrs, staged_api)]`
- crate/item attribute `#[stable(feature = "rust1", since = "1.0.0")]`
- crate/item attribute `#[rustc_const_stable(since="1.0.0", feature = "mep")]`
- compiletest directive `run-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
