# Research: sources/rust/tests/ui/consts/miri_unleashed/drop.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `drop` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 21 lines and item counts of fn: 1, static: 2.

## Important APIs/data structures
- declares static `TEST_OK`
- declares static `TEST_BAD`
- declares function `main`
- imports `std::mem::ManuallyDrop`
- calls `Vec::new`
- calls `ManuallyDrop::new`

## Control flow
- try/desugaring or question-mark propagation
- manual drop semantics in const validation
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`
- `use std::mem::ManuallyDrop;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 4 inline expected-error annotations
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`
- inline diagnostic annotations: `4`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
