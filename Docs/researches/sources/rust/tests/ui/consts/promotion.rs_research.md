# Research: sources/rust/tests/ui/consts/promotion.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `promotion` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 53 lines and item counts of const: 1, fn: 3.

## Important APIs/data structures
- declares constant `C`
- declares function `assert_static`
- declares function `make_thing`
- declares function `main`
- imports `std::mem`
- calls `std::hint::black_box`

## Control flow
- conditional evaluation and branch pruning
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[allow(arithmetic_overflow)]`
- crate/item attribute `#[allow(unconditional_panic)]`
- compiletest directive `revisions: noopt opt opt_with_overflow_checks`
- compiletest directive `build-pass`
- `use std::mem;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `revisions: noopt opt opt_with_overflow_checks`; `[noopt]compile-flags: -C opt-level=0`; `[opt]compile-flags: -O`; `[opt_with_overflow_checks]compile-flags: -C overflow-checks=on -O`; `build-pass`
- inline diagnostic annotations: `0`
- expected to build successfully
- research generation did not invoke `rustc` or compiletest for this file
