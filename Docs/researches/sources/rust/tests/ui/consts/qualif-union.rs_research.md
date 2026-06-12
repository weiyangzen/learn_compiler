# Research: sources/rust/tests/ui/consts/qualif-union.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `qualif-union` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 33 lines and item counts of const: 5, fn: 1, union: 1.

## Important APIs/data structures
- declares `union U`
- declares constant `C1`
- declares constant `C2`
- declares constant `C3`
- declares constant `C4`
- declares constant `C5`
- declares function `main`
- imports `std::cell::Cell`
- imports `std::mem::ManuallyDrop`
- calls `ManuallyDrop::new`
- calls `Cell::new`

## Control flow
- while loops during const evaluation
- for-loop lowering in const contexts
- unsafe operations inside const/static evaluation
- interior mutability and Freeze/Sync checks
- manual drop semantics in const validation
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- `use std::cell::Cell;`
- `use std::mem::ManuallyDrop;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 5 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- drop elaboration and precise live-drop analysis can affect the outcome
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `5`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
