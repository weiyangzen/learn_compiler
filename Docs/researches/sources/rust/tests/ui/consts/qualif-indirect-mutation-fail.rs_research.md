# Research: sources/rust/tests/ui/consts/qualif-indirect-mutation-fail.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `qualif-indirect-mutation-fail` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 61 lines and item counts of const: 2, fn: 5.

## Important APIs/data structures
- declares constant `A1`
- declares constant `A2`
- declares function `f`
- declares function `g1`
- declares function `g2`
- declares function `address_of_mut`
- declares function `address_of_const`
- calls `String::new`
- calls `std::mem::swap`
- calls `std::mem::forget`
- uses macro `addr_of_mut!`
- uses macro `addr_of!`

## Control flow
- destructor eligibility in const contexts
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(const_precise_live_drops)]`
- compiletest directive `compile-flags: --crate-type=lib`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 11 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- directives: `compile-flags: --crate-type=lib`
- inline diagnostic annotations: `11`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
