# Research: sources/rust/tests/ui/consts/constifconst-call-in-const-position.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `constifconst-call-in-const-position` to exercise a known compiler bug regression around constants, statics, promotion, or const functions. It is a focused Rust source file with 22 lines and item counts of fn: 4, impl: 1, trait: 1.

## Important APIs/data structures
- declares function `a`
- declares function `foo`
- declares function `main`
- calls `T::a`

## Control flow
- for-loop lowering in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility

## Dependencies
- crate/item attribute `#[feature(const_trait_impl, generic_const_exprs)]`
- crate/item attribute `#[allow(incomplete_features)]`
- compiletest directive `known-bug: #102498`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `known-bug: #102498`
- inline diagnostic annotations: `0`
- outcome is inferred from default UI harness conventions and file annotations
- research generation did not invoke `rustc` or compiletest for this file
