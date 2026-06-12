# Research: sources/rust/tests/ui/consts/precise-drop-allow-const-fn-unstable.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `precise-drop-allow-const-fn-unstable` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 17 lines and item counts of fn: 1.

## Important APIs/data structures
- declares function `unwrap`
- uses macro `panic!`

## Control flow
- match expressions/pattern selection
- panic paths in compile-time evaluation
- const functions are evaluated or type-checked for const-call eligibility

## Dependencies
- crate/item attribute `#[feature(staged_api, rustc_attrs)]`
- crate/item attribute `#[stable(feature = "rust_test", since = "1.0.0")]`
- crate/item attribute `#[rustc_const_stable(feature = "rust_test", since = "1.0.0")]`
- crate/item attribute `#[cfg_attr(allow, rustc_allow_const_fn_unstable(const_precise_live_drops))]`
- compiletest directive `revisions: allow not_allow`
- compiletest directive `compile-flags: --crate-type=lib -Cinstrument-coverage  -Zno-profiler-runtime`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- directives: `revisions: allow not_allow`; `compile-flags: --crate-type=lib -Cinstrument-coverage  -Zno-profiler-runtime`; `[allow] check-pass`
- inline diagnostic annotations: `0`
- outcome is inferred from default UI harness conventions and file annotations
- research generation did not invoke `rustc` or compiletest for this file
