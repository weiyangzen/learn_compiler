# Research: sources/rust/tests/ui/consts/const_discriminant.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const_discriminant` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 34 lines and item counts of const: 4, enum: 3, fn: 1.

## Important APIs/data structures
- declares `enum Test`
- declares `enum Void`
- declares `enum SingleVariant`
- declares constant `TEST_A`
- declares constant `TEST_A_OTHER`
- declares constant `TEST_B`
- declares constant `TEST_V`
- declares function `main`
- imports `std::mem::{discriminant, Discriminant}`
- imports `std::hint::black_box`
- calls `Test::A`
- uses macro `assert_eq!`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[allow(dead_code)]`
- compiletest directive `run-pass`
- `use std::mem::{discriminant, Discriminant};`
- `use std::hint::black_box;`
- standard library APIs referenced via `std::...`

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
