# Research: sources/rust/tests/ui/consts/recursive-zst-static.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `recursive-zst-static` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 18 lines and item counts of fn: 1, static: 3.

## Important APIs/data structures
- declares static `FOO`
- declares static `A`
- declares static `B`
- declares function `main`

## Control flow
- for-loop lowering in const contexts
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `revisions: default unleash`
- compiletest directive `ignore-parallel-frontend  query cycle`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `revisions: default unleash`; `[unleash]compile-flags: -Zunleash-the-miri-inside-of-you`; `ignore-parallel-frontend  query cycle`
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
