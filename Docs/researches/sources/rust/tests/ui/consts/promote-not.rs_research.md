# Research: sources/rust/tests/ui/consts/promote-not.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `promote-not` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 101 lines and item counts of const: 6, fn: 6, static: 2, union: 2.

## Important APIs/data structures
- declares `union U`
- declares `union UnionWithCell`
- declares constant `TEST_UNION`
- declares constant `TEST_INTERIOR_MUT`
- declares constant `TEST_DROP_OUTER_SCOPE`
- declares constant `TEST_DROP_NOT_PROMOTE`
- declares constant `Y`
- declares constant `TEST_DROP`
- declares static `TEST1`
- declares static `TEST2`
- declares function `promote_cal`
- declares function `foo`

## Control flow
- while loops during const evaluation
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- short-circuit boolean evaluation
- unsafe operations inside const/static evaluation
- panic paths in compile-time evaluation
- interior mutability and Freeze/Sync checks
- manual drop semantics in const validation
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[allow(unconditional_panic)]`
- `use std::cell::Cell;`
- `use std::convert::identity;`
- `use std::mem::ManuallyDrop;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 27 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- drop elaboration and precise live-drop analysis can affect the outcome
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `27`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
