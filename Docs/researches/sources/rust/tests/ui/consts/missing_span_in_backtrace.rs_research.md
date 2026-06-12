# Research: sources/rust/tests/ui/consts/missing_span_in_backtrace.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `missing_span_in_backtrace` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 26 lines and item counts of const: 1, fn: 1.

## Important APIs/data structures
- declares constant `X`
- declares function `main`
- imports `std::{
    mem::{self, MaybeUninit},
    ptr,
}`
- calls `ptr::swap_nonoverlapping`

## Control flow
- unsafe operations inside const/static evaluation
- partial initialization/drop tracking
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `ignore-backends: gcc`
- compiletest directive `compile-flags: -Z ui-testing=no --diagnostic-width=80`
- compiletest directive `ignore-parallel-frontend different alloc ids`
- `use std::{
    mem::{self, MaybeUninit},
    ptr,
};`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve

## Test/build signals
- directives: `ignore-backends: gcc`; `compile-flags: -Z ui-testing=no --diagnostic-width=80`; `ignore-parallel-frontend different alloc ids`
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
