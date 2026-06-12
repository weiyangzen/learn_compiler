# Research: sources/rust/tests/ui/consts/promoted_const_call5.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `promoted_const_call5` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 42 lines and item counts of const: 2, fn: 4.

## Important APIs/data structures
- declares constant `C`
- declares constant `_`
- declares function `id`
- declares function `new_string`
- declares function `new_manually_drop`
- declares function `main`
- calls `String::new`
- calls `std::mem::ManuallyDrop::new`

## Control flow
- while loops during const evaluation
- manual drop semantics in const validation
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(rustc_attrs)]`
- crate/item attribute `#[feature(staged_api)]`
- crate/item attribute `#[stable(feature = "a", since = "1.0.0")]`
- crate/item attribute `#[rustc_promotable]`
- crate/item attribute `#[rustc_const_stable(feature = "a", since = "1.0.0")]`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 5 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `5`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
