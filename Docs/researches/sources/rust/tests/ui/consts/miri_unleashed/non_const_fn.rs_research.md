# Research: sources/rust/tests/ui/consts/miri_unleashed/non_const_fn.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `non_const_fn` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 12 lines and item counts of fn: 2, static: 1.

## Important APIs/data structures
- declares static `C`
- declares function `foo`
- declares function `main`

## Control flow
- try/desugaring or question-mark propagation
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
