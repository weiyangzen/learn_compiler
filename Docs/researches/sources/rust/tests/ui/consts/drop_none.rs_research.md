# Research: sources/rust/tests/ui/consts/drop_none.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `drop_none` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 13 lines and item counts of const: 2, fn: 2, impl: 1, struct: 1.

## Important APIs/data structures
- declares `struct A`
- declares constant `FOO`
- declares constant `BAR`
- declares function `drop`
- declares function `main`

## Control flow
- for-loop lowering in const contexts
- try/desugaring or question-mark propagation
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[allow(dead_code)]`
- compiletest directive `build-pass (FIXME(62277): could be check-pass?)`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- directives: `build-pass (FIXME(62277): could be check-pass?)`
- inline diagnostic annotations: `0`
- expected to build successfully
- research generation did not invoke `rustc` or compiletest for this file
