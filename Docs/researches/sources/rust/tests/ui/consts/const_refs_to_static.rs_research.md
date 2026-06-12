# Research: sources/rust/tests/ui/consts/const_refs_to_static.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const_refs_to_static` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 23 lines and item counts of const: 4, fn: 1, static: 3.

## Important APIs/data structures
- declares constant `C1`
- declares constant `C1_READ`
- declares constant `C2`
- declares constant `NOT_VALID_AS_PATTERN`
- declares static `S`
- declares static `S_MUT`
- declares static `FOO`
- declares function `main`
- imports `std::sync::atomic::AtomicU32`
- calls `AtomicU32::new`
- uses macro `assert!`
- uses macro `addr_of!`

## Control flow
- match expressions/pattern selection
- unsafe operations inside const/static evaluation
- assertions evaluated at compile time or runtime
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[allow(unused)]`
- compiletest directive `run-pass`
- `use std::sync::atomic::AtomicU32;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
