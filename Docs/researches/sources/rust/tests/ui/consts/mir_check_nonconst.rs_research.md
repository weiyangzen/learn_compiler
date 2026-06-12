# Research: sources/rust/tests/ui/consts/mir_check_nonconst.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `mir_check_nonconst` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 11 lines and item counts of fn: 2, static: 1, struct: 1.

## Important APIs/data structures
- declares `struct Foo`
- declares static `foo`
- declares function `bar`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[allow(dead_code)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
