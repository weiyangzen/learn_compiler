# Research: sources/rust/tests/ui/consts/mut-ptr-to-static.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `mut-ptr-to-static` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 36 lines and item counts of fn: 1, static: 4, struct: 1.

## Important APIs/data structures
- declares `struct SyncPtr`
- declares static `STATIC`
- declares static `INTERIOR_MUTABLE_STATIC`
- declares static `PTR`
- declares static `INTERIOR_MUTABLE_PTR`
- declares function `main`
- imports `std::cell::SyncUnsafeCell`
- imports `std::ptr`
- calls `SyncUnsafeCell::new`
- uses macro `addr_of_mut!`
- uses macro `addr_of!`
- uses macro `assert_eq!`

## Control flow
- for-loop lowering in const contexts
- unsafe operations inside const/static evaluation
- interior mutability and Freeze/Sync checks
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[feature(sync_unsafe_cell)]`
- crate/item attribute `#[repr(C)]`
- compiletest directive `run-pass`
- `use std::cell::SyncUnsafeCell;`
- `use std::ptr;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- outcome is inferred from default UI harness conventions and file annotations
- research generation did not invoke `rustc` or compiletest for this file
