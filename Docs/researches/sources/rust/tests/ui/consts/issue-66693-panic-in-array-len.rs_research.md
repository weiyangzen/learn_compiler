# Research: sources/rust/tests/ui/consts/issue-66693-panic-in-array-len.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `issue-66693-panic-in-array-len` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 16 lines and item counts of fn: 1.

## Important APIs/data structures
- declares function `main`
- uses macro `panic!`

## Control flow
- for-loop lowering in const contexts
- panic paths in compile-time evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `edition:2015..2021`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations

## Test/build signals
- directives: `edition:2015..2021`
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
