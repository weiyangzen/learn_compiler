# Research: sources/rust/tests/ui/consts/empty-array-index-in-struct-init.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `empty-array-index-in-struct-init` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 11 lines and item counts of fn: 1, struct: 1.

## Important APIs/data structures
- declares `struct S`
- declares function `ice`

## Control flow
- for-loop lowering in const contexts

## Dependencies
- crate/item attribute `#[crate_type = "lib"]`
- crate/item attribute `#[allow(unconditional_panic)]`
- compiletest directive `build-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `build-pass`
- inline diagnostic annotations: `0`
- expected to build successfully
- research generation did not invoke `rustc` or compiletest for this file
