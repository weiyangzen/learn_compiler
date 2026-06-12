# Research: sources/rust/tests/ui/consts/offset_from.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `offset_from` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 56 lines and item counts of const: 5, fn: 1, struct: 2.

## Important APIs/data structures
- declares `struct Struct`
- declares `struct Struct2`
- declares constant `OFFSET`
- declares constant `OFFSET_2`
- declares constant `OVERFLOW`
- declares constant `OFFSET_EQUAL_INTS`
- declares constant `OFFSET_UNSIGNED`
- declares function `main`
- uses macro `assert_eq!`

## Control flow
- unsafe operations inside const/static evaluation
- pointer offset calculations
- partial initialization/drop tracking
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[repr(C)]`
- compiletest directive `run-pass`
- standard library APIs referenced via `std::...`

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
