# Research: sources/rust/tests/ui/consts/const_in_pattern/f16-f128-const-reassign.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `f16-f128-const-reassign` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 14 lines and item counts of const: 2, fn: 1.

## Important APIs/data structures
- declares constant `h`
- declares constant `q`
- declares function `main`
- uses macro `unreachable!`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[feature(f128)]`
- crate/item attribute `#[feature(f16)]`
- crate/item attribute `#[allow(non_upper_case_globals)]`
- compiletest directive `check-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `check-pass`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
