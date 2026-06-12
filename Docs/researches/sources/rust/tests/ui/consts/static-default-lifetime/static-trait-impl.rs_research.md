# Research: sources/rust/tests/ui/consts/static-default-lifetime/static-trait-impl.rs

## Purpose
This UI test targets default static lifetime inference in const/static contexts, using `static-trait-impl` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 33 lines and item counts of const: 5, fn: 1, impl: 4, struct: 4, trait: 1.

## Important APIs/data structures
- declares `trait Bar`
- declares `struct A`
- declares `struct B`
- declares `struct C`
- declares constant `STATIC`
- declares function `main`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[deny(elided_lifetimes_in_associated_constant)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 3 inline expected-error annotations

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `3`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
