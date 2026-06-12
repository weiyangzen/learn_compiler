# Research: sources/rust/tests/ui/consts/miri_unleashed/slice_eq.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `slice_eq` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 13 lines and item counts of const: 3, fn: 1.

## Important APIs/data structures
- declares constant `EMPTY_SLICE`
- declares constant `EMPTY_EQ`
- declares constant `EMPTY_EQ2`
- declares function `main`
- uses macro `assert!`

## Control flow
- assertions evaluated at compile time or runtime
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[feature(const_raw_ptr_comparison)]`
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`
- compiletest directive `run-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`; `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
