# Research: sources/rust/tests/ui/consts/min_const_fn/min_const_fn_unsafe_ok.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `min_const_fn_unsafe_ok` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 52 lines and item counts of const: 12, fn: 6.

## Important APIs/data structures
- declares function `ret_i32_no_unsafe`
- declares function `ret_null_ptr_no_unsafe`
- declares function `ret_null_mut_ptr_no_unsafe`
- declares function `no_unsafe`
- declares function `call_unsafe_const_fn`
- declares function `call_unsafe_generic_const_fn`
- declares function `call_unsafe_generic_cell_const_fn`
- declares function `call_unsafe_const_unsafe_fn`
- declares function `call_unsafe_generic_const_unsafe_fn`
- declares function `call_unsafe_generic_cell_const_unsafe_fn`
- declares function `call_unsafe_const_unsafe_fn_immediate`
- declares function `call_unsafe_generic_const_unsafe_fn_immediate`

## Control flow
- unsafe operations inside const/static evaluation
- interior mutability and Freeze/Sync checks
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- compiletest directive `check-pass`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `check-pass`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
