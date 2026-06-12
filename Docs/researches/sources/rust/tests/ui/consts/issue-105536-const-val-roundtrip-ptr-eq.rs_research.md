# Research: sources/rust/tests/ui/consts/issue-105536-const-val-roundtrip-ptr-eq.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `issue-105536-const-val-roundtrip-ptr-eq` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 31 lines and item counts of const: 5, fn: 2, static: 1.

## Important APIs/data structures
- declares constant `PTR_U8`
- declares constant `CONST_U8_REF`
- declares constant `CONST_U8_PTR`
- declares constant `PTR_U16`
- declares constant `CONST_U16_REF`
- declares static `STATIC_U8_REF`
- declares function `const_u8_fn`
- declares function `main`
- imports `std::ptr::NonNull`
- imports `std::slice::from_raw_parts`
- calls `NonNull::dangling`
- uses macro `assert_eq!`

## Control flow
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- compiletest directive `run-pass`
- `use std::ptr::NonNull;`
- `use std::slice::from_raw_parts;`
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
