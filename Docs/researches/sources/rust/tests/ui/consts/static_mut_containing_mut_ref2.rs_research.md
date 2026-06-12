# Research: sources/rust/tests/ui/consts/static_mut_containing_mut_ref2.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `static_mut_containing_mut_ref2` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 10 lines and item counts of fn: 1, static: 2.

## Important APIs/data structures
- declares static `STDERR_BUFFER_SPACE`
- declares static `STDERR_BUFFER`
- declares function `main`

## Control flow
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[allow(static_mut_refs)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
