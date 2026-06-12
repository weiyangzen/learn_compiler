# Research: sources/rust/tests/ui/consts/miri_unleashed/inline_asm.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `inline_asm` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 14 lines and item counts of fn: 1, static: 1.

## Important APIs/data structures
- declares static `TEST_BAD`
- declares function `main`
- imports `std::arch::asm`
- uses macro `asm!`

## Control flow
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- inline assembly restriction handling
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`
- `use std::arch::asm;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`; `only-x86_64`
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
