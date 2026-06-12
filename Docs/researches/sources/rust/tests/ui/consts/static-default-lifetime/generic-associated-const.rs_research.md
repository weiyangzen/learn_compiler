# Research: sources/rust/tests/ui/consts/static-default-lifetime/generic-associated-const.rs

## Purpose
This UI test targets default static lifetime inference in const/static contexts, using `generic-associated-const` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 18 lines and item counts of const: 4, fn: 1, impl: 1, struct: 1, trait: 1.

## Important APIs/data structures
- declares `struct A`
- declares `trait Trait`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[deny(elided_lifetimes_in_associated_constant)]`
- crate/item attribute `#[feature(generic_const_items)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 3 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `3`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
