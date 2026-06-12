# Research: sources/rust/tests/ui/consts/promotion-mutable-ref.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `promotion-mutable-ref` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 16 lines and item counts of fn: 1, static: 2.

## Important APIs/data structures
- declares static `TEST`
- declares static `TEST2`
- declares function `main`
- uses macro `assert_eq!`

## Control flow
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[allow(unused)]`
- compiletest directive `run-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
