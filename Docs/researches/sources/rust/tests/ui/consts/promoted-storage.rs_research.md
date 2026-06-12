# Research: sources/rust/tests/ui/consts/promoted-storage.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `promoted-storage` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 20 lines and item counts of const: 1, fn: 1.

## Important APIs/data structures
- declares constant `C`
- declares function `main`
- imports `std::cell::Cell`
- calls `Cell::new`

## Control flow
- while loops during const evaluation
- interior mutability and Freeze/Sync checks
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- compiletest directive `check-pass`
- `use std::cell::Cell;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `check-pass`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
