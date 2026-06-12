# Research: sources/rust/tests/ui/consts/min_const_fn/recursive_const_stab_unmarked_crate_imports.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `recursive_const_stab_unmarked_crate_imports` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 21 lines and item counts of fn: 2.

## Important APIs/data structures
- declares function `stable_fn`
- declares function `main`
- calls `unstable_if_unmarked_const_fn_crate::expose_on_stable`
- calls `unstable_if_unmarked_const_fn_crate::not_stably_const`
- calls `unmarked_const_fn_crate::just_a_fn`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(staged_api, rustc_private)]`
- crate/item attribute `#[stable(since = "1.0.0", feature = "stable")]`
- crate/item attribute `#[stable(feature = "rust1", since = "1.0.0")]`
- crate/item attribute `#[rustc_const_stable(feature = "rust1", since = "1.0.0")]`
- compiletest directive `aux-build:unstable_if_unmarked_const_fn_crate.rs`
- compiletest directive `aux-build:unmarked_const_fn_crate.rs`
- external crate `unmarked_const_fn_crate`
- external crate `unstable_if_unmarked_const_fn_crate`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.
- Auxiliary crate directives make this file a cross-crate test entry point.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `aux-build:unstable_if_unmarked_const_fn_crate.rs`; `aux-build:unmarked_const_fn_crate.rs`
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
