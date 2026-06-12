# Research: sources/rust/tests/ui/consts/min_const_fn/auxiliary/unstable_if_unmarked_const_fn_crate.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `unstable_if_unmarked_const_fn_crate` to exercise compiler acceptance or rejection around constants, statics, promotion, or const functions. It is a focused Rust source file with 8 lines and item counts of fn: 2.

## Important APIs/data structures
- declares function `not_stably_const`
- declares function `expose_on_stable`

## Control flow
- const functions are evaluated or type-checked for const-call eligibility

## Dependencies
- crate/item attribute `#[feature(rustc_attrs)]`
- crate/item attribute `#[rustc_const_stable_indirect]`
- compiletest directive `compile-flags: -Zforce-unstable-if-unmarked`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `compile-flags: -Zforce-unstable-if-unmarked`
- inline diagnostic annotations: `0`
- outcome is inferred from default UI harness conventions and file annotations
- research generation did not invoke `rustc` or compiletest for this file
