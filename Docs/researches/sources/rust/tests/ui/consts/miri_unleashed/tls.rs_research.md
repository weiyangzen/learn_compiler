# Research: sources/rust/tests/ui/consts/miri_unleashed/tls.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `tls` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 25 lines and item counts of fn: 1, static: 3.

## Important APIs/data structures
- declares static `A`
- declares static `TEST_BAD`
- declares static `TEST_BAD_REF`
- declares function `main`
- imports `std::thread`

## Control flow
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(thread_local)]`
- crate/item attribute `#[thread_local]`
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`
- `use std::thread;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 3 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`
- inline diagnostic annotations: `3`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
