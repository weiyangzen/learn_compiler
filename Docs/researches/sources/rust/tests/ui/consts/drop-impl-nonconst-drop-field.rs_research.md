# Research: sources/rust/tests/ui/consts/drop-impl-nonconst-drop-field.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `drop-impl-nonconst-drop-field` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 32 lines and item counts of fn: 5, impl: 2, struct: 4.

## Important APIs/data structures
- declares `struct NotConstDrop`
- declares `struct ConstDrop`
- declares `struct ConstDrop2`
- declares `struct ConstDrop3`
- declares function `drop`
- declares function `main`
- imports `std::marker::Destruct`

## Control flow
- for-loop lowering in const contexts
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(const_trait_impl)]`
- crate/item attribute `#[feature(const_destruct)]`
- `use std::marker::Destruct;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
