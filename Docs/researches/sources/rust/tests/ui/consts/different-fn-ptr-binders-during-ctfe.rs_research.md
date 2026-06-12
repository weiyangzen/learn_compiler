# Research: sources/rust/tests/ui/consts/different-fn-ptr-binders-during-ctfe.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `different-fn-ptr-binders-during-ctfe` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 9 lines and item counts of fn: 2.

## Important APIs/data structures
- declares function `cmp`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[cfg_attr(gated, feature(const_trait_impl))]`
- compiletest directive `revisions: stable gated`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations

## Test/build signals
- directives: `revisions: stable gated`
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
