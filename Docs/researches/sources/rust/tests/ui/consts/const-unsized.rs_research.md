# Research: sources/rust/tests/ui/consts/const-unsized.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const-unsized` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 19 lines and item counts of const: 2, fn: 1, static: 2.

## Important APIs/data structures
- declares constant `CONST_0`
- declares constant `CONST_FOO`
- declares static `STATIC_1`
- declares static `STATIC_BAR`
- declares function `main`
- imports `std::fmt::Debug`
- uses macro `println!`

## Control flow
- for-loop lowering in const contexts
- try/desugaring or question-mark propagation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- `use std::fmt::Debug;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 6 inline expected-error annotations

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `6`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
