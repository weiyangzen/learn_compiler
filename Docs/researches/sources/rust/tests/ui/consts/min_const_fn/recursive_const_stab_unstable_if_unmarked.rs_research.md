# Research: sources/rust/tests/ui/consts/min_const_fn/recursive_const_stab_unstable_if_unmarked.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `recursive_const_stab_unstable_if_unmarked` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 24 lines and item counts of const: 1, fn: 3.

## Important APIs/data structures
- declares function `not_stably_const`
- declares function `expose_on_stable`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(const_async_blocks, rustc_attrs)]`
- crate/item attribute `#[rustc_const_stable_indirect]`
- compiletest directive `compile-flags: -Zforce-unstable-if-unmarked`
- compiletest directive `edition: 2021`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `compile-flags: -Zforce-unstable-if-unmarked`; `edition: 2021`
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
