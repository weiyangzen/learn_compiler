# Research: sources/rust/tests/ui/consts/const_in_pattern/custom-eq-branch-pass.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `custom-eq-branch-pass` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 42 lines and item counts of const: 2, enum: 1, fn: 2, impl: 2, struct: 1.

## Important APIs/data structures
- declares `struct CustomEq`
- declares `enum Foo`
- declares constant `BAR_BAZ`
- declares constant `EMPTY`
- declares function `eq`
- declares function `main`
- calls `Foo::Qux`
- uses macro `panic!`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- panic paths in compile-time evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[derive(PartialEq, Eq)]`
- crate/item attribute `#[allow(unused)]`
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
