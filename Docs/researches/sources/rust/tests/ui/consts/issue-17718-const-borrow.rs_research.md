# Research: sources/rust/tests/ui/consts/issue-17718-const-borrow.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `issue-17718-const-borrow` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 14 lines and item counts of const: 5, fn: 1, struct: 1.

## Important APIs/data structures
- declares `struct C`
- declares constant `A`
- declares constant `B`
- declares constant `D`
- declares constant `E`
- declares constant `F`
- declares function `main`
- imports `std::cell::UnsafeCell`
- calls `UnsafeCell::new`

## Control flow
- interior mutability and Freeze/Sync checks
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- `use std::cell::UnsafeCell;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 3 inline expected-error annotations
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `3`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
