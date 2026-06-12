# Research: sources/rust/tests/ui/consts/const-unstable-intrinsic.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const-unstable-intrinsic` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 59 lines and item counts of const: 5, fn: 2, mod: 1.

## Important APIs/data structures
- declares function `main`
- declares function `const_main`
- declares function `size_of_val`
- declares function `align_of_val`
- declares function `copy`
- calls `unstable_intrinsic::size_of_val`
- calls `unstable_intrinsic::align_of_val`
- calls `super::size_of_val`

## Control flow
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(staged_api, rustc_attrs, intrinsics)]`
- crate/item attribute `#[stable(since = "1.0.0", feature = "stable")]`
- crate/item attribute `#[feature(local)]`
- crate/item attribute `#[unstable(feature = "local", issue = "42")]`
- crate/item attribute `#[rustc_intrinsic]`
- crate/item attribute `#[rustc_const_unstable(feature = "local", issue = "42")]`
- crate/item attribute `#[stable(feature = "rust1", since = "1.0.0")]`
- crate/item attribute `#[rustc_const_stable(feature = "const_intrinsic_copy", since = "1.63.0")]`
- crate/item attribute `#[inline]`
- compiletest directive `aux-build:unstable_intrinsic.rs`
- external crate `unstable_intrinsic`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.
- Auxiliary crate directives make this file a cross-crate test entry point.

## Risks
- diagnostic-sensitive test with 8 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `aux-build:unstable_intrinsic.rs`
- inline diagnostic annotations: `8`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
