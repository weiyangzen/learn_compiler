# Research: sources/rust/tests/ui/consts/miri_unleashed/mutating_global.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `mutating_global` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 14 lines and item counts of fn: 1, static: 2.

## Important APIs/data structures
- declares static `GLOBAL`
- declares static `MUTATING_GLOBAL`
- declares function `main`

## Control flow
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
