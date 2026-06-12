# Research: sources/rust/tests/ui/consts/invalid_promotion.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `invalid_promotion` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 18 lines and item counts of fn: 3, impl: 1, struct: 1.

## Important APIs/data structures
- declares `struct Hz`
- declares function `num`
- declares function `normalized`
- declares function `as_u32`

## Control flow
- try/desugaring or question-mark propagation
- const functions are evaluated or type-checked for const-call eligibility

## Dependencies
- compiletest directive `build-pass (FIXME(62277): could be check-pass?)`
- compiletest directive `compile-flags: --crate-type=lib`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `build-pass (FIXME(62277): could be check-pass?)`; `compile-flags: --crate-type=lib`
- inline diagnostic annotations: `0`
- expected to build successfully
- research generation did not invoke `rustc` or compiletest for this file
