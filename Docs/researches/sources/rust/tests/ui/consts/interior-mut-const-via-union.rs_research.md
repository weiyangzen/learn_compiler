# Research: sources/rust/tests/ui/consts/interior-mut-const-via-union.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `interior-mut-const-via-union` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 37 lines and item counts of const: 1, enum: 1, fn: 1, struct: 1, union: 1.

## Important APIs/data structures
- declares `struct S`
- declares `enum E`
- declares `union U`
- declares constant `C`
- declares function `main`
- imports `std::cell::Cell`
- imports `std::mem::ManuallyDrop`

## Control flow
- unsafe operations inside const/static evaluation
- interior mutability and Freeze/Sync checks
- manual drop semantics in const validation
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[repr(C)]`
- crate/item attribute `#[repr(u32)]`
- compiletest directive `ignore-parallel-frontend different alloc ids`
- `use std::cell::Cell;`
- `use std::mem::ManuallyDrop;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- drop elaboration and precise live-drop analysis can affect the outcome
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `build-fail`; `stderr-per-bitwidth`; `ignore-parallel-frontend different alloc ids`
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
