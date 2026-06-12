# Research: sources/rust/tests/ui/consts/static-lifetime-inference-from-const-array.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `static-lifetime-inference-from-const-array` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 12 lines and item counts of const: 1, fn: 2.

## Important APIs/data structures
- declares constant `FOO`
- declares function `find`
- declares function `main`
- uses macro `format!`

## Control flow
- for-loop lowering in const contexts
- short-circuit boolean evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[allow(unused_variables)]`
- compiletest directive `run-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
