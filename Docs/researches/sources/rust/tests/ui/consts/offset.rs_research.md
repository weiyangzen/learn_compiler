# Research: sources/rust/tests/ui/consts/offset.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `offset` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 112 lines and item counts of const: 10, fn: 1, static: 5, struct: 1.

## Important APIs/data structures
- declares `struct Struct`
- declares constant `OFFSET_ZST`
- declares constant `OFFSET_ZERO`
- declares constant `OFFSET_ONE`
- declares constant `OFFSET_DANGLING`
- declares constant `OFFSET_UNALIGNED`
- declares constant `WRAP_OFFSET_NO_CHANGE`
- declares constant `WRAP_ADDRESS_SPACE`
- declares constant `WRAP_SIZE_OF`
- declares constant `WRAP_INTEGER_POINTER`
- declares constant `WRAP_NULL`
- declares static `S`

## Control flow
- conditional evaluation and branch pruning
- unsafe operations inside const/static evaluation
- assertions evaluated at compile time or runtime
- pointer offset calculations
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[repr(C)]`
- compiletest directive `run-pass`
- `use std::ptr;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- validity/UB expectations are tightly coupled to interpreter rules

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
