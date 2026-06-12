# Research: sources/rust/tests/ui/consts/miri_unleashed/static-no-inner-mut.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `static-no-inner-mut` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 42 lines and item counts of fn: 1, static: 7, struct: 1.

## Important APIs/data structures
- declares `struct SyncPtr`
- declares static `REF`
- declares static `REFMUT`
- declares static `REF2`
- declares static `REFMUT2`
- declares static `RAW_SYNC`
- declares static `RAW_MUT_CAST`
- declares static `RAW_MUT_COERCE`
- declares function `main`
- imports `std::sync::atomic::*`
- calls `AtomicI32::new`

## Control flow
- for-loop lowering in const contexts
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- interior mutability and Freeze/Sync checks
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`
- compiletest directive `ignore-parallel-frontend different alloc ids`
- `use std::sync::atomic::*;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 7 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `stderr-per-bitwidth`; `compile-flags: -Zunleash-the-miri-inside-of-you`; `ignore-parallel-frontend different alloc ids`
- inline diagnostic annotations: `7`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
