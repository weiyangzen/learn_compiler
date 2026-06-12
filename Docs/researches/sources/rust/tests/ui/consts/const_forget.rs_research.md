# Research: sources/rust/tests/ui/consts/const_forget.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const_forget` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 22 lines and item counts of const: 2, fn: 2.

## Important APIs/data structures
- declares constant `_`
- declares function `const_forget_box`
- declares function `main`
- imports `std::mem::forget`

## Control flow
- try/desugaring or question-mark propagation
- heap allocation syntax or boxed values in consts
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[allow(forgetting_copy_types)]`
- crate/item attribute `#[allow(unused)]`
- compiletest directive `check-pass`
- `use std::mem::forget;`
- standard library APIs referenced via `std::...`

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
