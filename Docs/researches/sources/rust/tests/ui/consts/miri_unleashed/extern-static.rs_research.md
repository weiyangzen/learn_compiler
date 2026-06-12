# Research: sources/rust/tests/ui/consts/miri_unleashed/extern-static.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `extern-static` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 22 lines and item counts of fn: 1, static: 4.

## Important APIs/data structures
- declares static `DATA`
- declares static `TEST_READ`
- declares static `TEST_WRITE`
- declares static `TEST_REF`
- declares function `main`

## Control flow
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(thread_local)]`
- crate/item attribute `#[allow(static_mut_refs)]`
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`
- foreign `extern` block

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
