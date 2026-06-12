# Research: sources/rust/tests/ui/consts/load-preserves-partial-init.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `load-preserves-partial-init` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 35 lines and item counts of const: 2, fn: 3, union: 1.

## Important APIs/data structures
- declares `union BagOfBits`
- declares constant `CONST_ARRAY_BAG`
- declares constant `CONST_USIZE_BAG`
- declares function `make_1u8_bag`
- declares function `check_bag`
- declares function `main`
- uses macro `assert!`
- uses macro `assert_eq!`

## Control flow
- unsafe operations inside const/static evaluation
- assertions evaluated at compile time or runtime
- partial initialization/drop tracking
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation

## Dependencies
- compiletest directive `run-pass`
- core library APIs referenced via `core::...`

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
