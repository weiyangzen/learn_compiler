# Research: sources/rust/tests/ui/consts/rvalue-static-promotion.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `rvalue-static-promotion` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 19 lines and item counts of const: 2, fn: 1, struct: 1.

## Important APIs/data structures
- declares `struct Foo`
- declares constant `NONE_CELL_STRING`
- declares constant `FOO`
- declares function `main`
- imports `std::cell::Cell`

## Control flow
- interior mutability and Freeze/Sync checks
- heap allocation syntax or boxed values in consts
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- compiletest directive `run-pass`
- `use std::cell::Cell;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
