# Research: sources/rust/tests/ui/consts/static-default-lifetime/inner-item.rs

## Purpose
This UI test targets default static lifetime inference in const/static contexts, using `inner-item` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 21 lines and item counts of const: 3, fn: 4, impl: 1, struct: 1.

## Important APIs/data structures
- declares `struct Foo`
- declares constant `INNER`
- declares function `hello`
- declares function `implicit`
- declares function `fn_lifetime`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- compiletest directive `check-pass`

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
