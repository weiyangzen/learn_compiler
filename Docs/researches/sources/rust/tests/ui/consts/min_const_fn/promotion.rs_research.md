# Research: sources/rust/tests/ui/consts/min_const_fn/promotion.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `promotion` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 17 lines and item counts of fn: 7.

## Important APIs/data structures
- declares function `foo1`
- declares function `foo2`
- declares function `foo3`
- declares function `foo4`
- declares function `foo5`
- declares function `foo6`
- declares function `main`
- imports `std::cell::Cell`
- calls `Cell::new`

## Control flow
- while loops during const evaluation
- interior mutability and Freeze/Sync checks
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- `use std::cell::Cell;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 6 inline expected-error annotations
- drop elaboration and precise live-drop analysis can affect the outcome
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `6`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
