# Research: sources/rust/tests/ui/consts/copy-intrinsic.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `copy-intrinsic` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 42 lines and item counts of const: 5, fn: 1.

## Important APIs/data structures
- declares constant `COPY_ZERO`
- declares constant `COPY_OOB_1`
- declares constant `COPY_OOB_2`
- declares constant `COPY_SIZE_OVERFLOW`
- declares constant `COPY_NONOVERLAPPING_SIZE_OVERFLOW`
- declares function `main`
- imports `std::intrinsics::{copy, copy_nonoverlapping}`
- imports `std::mem`

## Control flow
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(core_intrinsics)]`
- compiletest directive `ignore-parallel-frontend different alloc ids`
- `use std::intrinsics::{copy, copy_nonoverlapping};`
- `use std::mem;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 4 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization
- validity/UB expectations are tightly coupled to interpreter rules

## Test/build signals
- directives: `ignore-parallel-frontend different alloc ids`
- inline diagnostic annotations: `4`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
