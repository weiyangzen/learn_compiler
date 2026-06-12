# Research: sources/rust/tests/ui/consts/std/conjure_zst.rs

## Purpose
This UI test targets standard-library const surface behavior, using `conjure_zst` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 10 lines and item counts of const: 2, fn: 1.

## Important APIs/data structures
- declares constant `INVALID`
- declares constant `VALID`
- declares function `main`
- imports `std::{convert::Infallible, mem}`
- calls `mem::conjure_zst`

## Control flow
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(mem_conjure_zst)]`
- `use std::{convert::Infallible, mem};`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
