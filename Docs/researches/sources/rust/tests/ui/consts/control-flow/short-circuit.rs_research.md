# Research: sources/rust/tests/ui/consts/control-flow/short-circuit.rs

## Purpose
This UI test targets const control-flow execution and diagnostics, using `short-circuit` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 12 lines and item counts of const: 2, fn: 1.

## Important APIs/data structures
- declares constant `TRUE`
- declares constant `FALSE`
- declares function `main`
- uses macro `panic!`
- uses macro `assert!`

## Control flow
- short-circuit boolean evaluation
- panic paths in compile-time evaluation
- assertions evaluated at compile time or runtime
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
