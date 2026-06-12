# Research: sources/rust/tests/ui/consts/recursive.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `recursive` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 9 lines and item counts of const: 1, fn: 2.

## Important APIs/data structures
- declares constant `X`
- declares function `f`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[allow(unused)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
