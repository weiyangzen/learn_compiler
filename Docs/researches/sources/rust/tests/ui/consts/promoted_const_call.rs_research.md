# Research: sources/rust/tests/ui/consts/promoted_const_call.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `promoted_const_call` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 20 lines and item counts of const: 1, fn: 2, impl: 1, struct: 1.

## Important APIs/data structures
- declares `struct Panic`
- declares constant `C`
- declares function `id`
- declares function `main`
- uses macro `panic!`

## Control flow
- while loops during const evaluation
- for-loop lowering in const contexts
- short-circuit boolean evaluation
- panic paths in compile-time evaluation
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(const_trait_impl, const_destruct)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 6 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `6`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
