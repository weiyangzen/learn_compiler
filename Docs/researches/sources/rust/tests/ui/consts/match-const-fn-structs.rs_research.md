# Research: sources/rust/tests/ui/consts/match-const-fn-structs.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `match-const-fn-structs` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 22 lines and item counts of const: 2, fn: 2, struct: 1.

## Important APIs/data structures
- declares `struct A`
- declares constant `A_1`
- declares constant `A_2`
- declares function `new`
- declares function `main`

## Control flow
- match expressions/pattern selection
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[allow(unused_variables)]`
- crate/item attribute `#[derive(Eq, PartialEq)]`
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
