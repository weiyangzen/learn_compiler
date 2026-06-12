# Research: sources/rust/tests/ui/consts/static_mut_containing_mut_ref.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `static_mut_containing_mut_ref` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 8 lines and item counts of fn: 1, static: 2.

## Important APIs/data structures
- declares static `STDERR_BUFFER_SPACE`
- declares static `STDERR_BUFFER`
- declares function `main`

## Control flow
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[allow(static_mut_refs)]`
- compiletest directive `build-pass (FIXME(62277): could be check-pass?)`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `build-pass (FIXME(62277): could be check-pass?)`
- inline diagnostic annotations: `0`
- expected to build successfully
- research generation did not invoke `rustc` or compiletest for this file
