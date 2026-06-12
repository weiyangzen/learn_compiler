# Research: sources/rust/tests/ui/consts/miri_unleashed/ptr_arith.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `ptr_arith` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 23 lines and item counts of fn: 1, static: 2.

## Important APIs/data structures
- declares static `PTR_INT_CAST`
- declares static `PTR_INT_TRANSMUTE`
- declares function `main`
- calls `std::mem::transmute`

## Control flow
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- bit reinterpretation and validity checking
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 3 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- validity/UB expectations are tightly coupled to interpreter rules
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`
- inline diagnostic annotations: `3`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
