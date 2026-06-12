# Research: sources/rust/tests/ui/consts/const-unsafe-fn.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const-unsafe-fn` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 21 lines and item counts of const: 4, fn: 1, impl: 1, struct: 1.

## Important APIs/data structures
- declares `struct Type`
- declares constant `VAL`
- declares constant `TYPE_INST`
- declares function `dummy`
- declares function `new`
- declares function `main`
- calls `Type::new`
- uses macro `assert_eq!`

## Control flow
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[allow(dead_code)]`
- compiletest directive `run-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
