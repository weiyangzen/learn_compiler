# Research: sources/rust/tests/ui/consts/offset_from_ub.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `offset_from_ub` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 141 lines and item counts of const: 17, fn: 1, struct: 1.

## Important APIs/data structures
- declares `struct Struct`
- declares constant `DIFFERENT_ALLOC`
- declares constant `NOT_PTR`
- declares constant `NOT_MULTIPLE_OF_SIZE`
- declares constant `DIFFERENT_INT`
- declares constant `OUT_OF_BOUNDS_1`
- declares constant `OUT_OF_BOUNDS_2`
- declares constant `DIFFERENT_ALLOC_UNSIGNED`
- declares constant `TOO_FAR_APART1`
- declares constant `TOO_FAR_APART2`
- declares constant `TOO_FAR_APART3`
- declares constant `WRONG_ORDER_UNSIGNED`

## Control flow
- unsafe operations inside const/static evaluation
- pointer offset calculations
- partial initialization/drop tracking
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(core_intrinsics)]`
- crate/item attribute `#[repr(C)]`
- compiletest directive `normalize-stderr: "\d+ bytes" -> "$$BYTES bytes"`
- `use std::intrinsics::{ptr_offset_from, ptr_offset_from_unsigned};`
- `use std::ptr;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 14 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `normalize-stderr: "\d+ bytes" -> "$$BYTES bytes"`; `dont-require-annotations: NOTE`
- inline diagnostic annotations: `14`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
