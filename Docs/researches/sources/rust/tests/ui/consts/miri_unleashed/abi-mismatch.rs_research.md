# Research: sources/rust/tests/ui/consts/miri_unleashed/abi-mismatch.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `abi-mismatch` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 17 lines and item counts of const: 1, fn: 2, static: 1.

## Important APIs/data structures
- declares static `VAL`
- declares function `c_fn`
- declares function `call_rust_fn`
- declares function `main`
- calls `std::mem::transmute`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- bit reinterpretation and validity checking
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `compile-flags: -Z unleash-the-miri-inside-of-you`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 5 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- validity/UB expectations are tightly coupled to interpreter rules

## Test/build signals
- directives: `compile-flags: -Z unleash-the-miri-inside-of-you`
- inline diagnostic annotations: `5`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
