# Research: sources/rust/tests/ui/consts/large_const_alloc.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `large_const_alloc` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 23 lines and item counts of const: 1, fn: 1, static: 1.

## Important APIs/data structures
- declares constant `FOO`
- declares static `FOO2`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `ignore-aarch64-unknown-linux-gnu`
- compiletest directive `ignore-aix`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations

## Test/build signals
- directives: `only-64bit`; `ignore-aarch64-unknown-linux-gnu`; `ignore-aix`
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
