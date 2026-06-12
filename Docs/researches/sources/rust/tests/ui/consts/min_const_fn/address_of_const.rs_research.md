# Research: sources/rust/tests/ui/consts/min_const_fn/address_of_const.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `address_of_const` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 17 lines and item counts of fn: 3, impl: 1, struct: 1.

## Important APIs/data structures
- declares `struct X`
- declares function `const_address_of_in_const`
- declares function `inherent_const_address_of_in_const`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility

## Dependencies
- compiletest directive `check-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `check-pass`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
