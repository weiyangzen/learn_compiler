# Research: sources/rust/tests/ui/consts/min_const_fn/allow_raw_ptr_dereference_const_fn.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `allow_raw_ptr_dereference_const_fn` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 9 lines and item counts of fn: 2.

## Important APIs/data structures
- declares function `test_fn`
- declares function `main`
- imports `std::ptr`
- uses macro `addr_of!`

## Control flow
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility

## Dependencies
- compiletest directive `check-pass`
- `use std::ptr;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve

## Test/build signals
- directives: `check-pass`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
