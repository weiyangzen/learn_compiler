# Research: sources/rust/tests/ui/consts/issue-70773-mir-typeck-lt-norm.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `issue-70773-mir-typeck-lt-norm` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 16 lines and item counts of const: 1, fn: 3, struct: 1.

## Important APIs/data structures
- declares `struct Hash`
- declares constant `HASH_LEN`
- declares function `init_hash`
- declares function `foo`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- compiletest directive `run-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
