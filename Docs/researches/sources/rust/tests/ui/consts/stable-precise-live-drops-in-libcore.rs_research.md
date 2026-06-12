# Research: sources/rust/tests/ui/consts/stable-precise-live-drops-in-libcore.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `stable-precise-live-drops-in-libcore` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 22 lines and item counts of enum: 1, fn: 2.

## Important APIs/data structures
- declares `enum Either`
- declares function `unwrap`
- declares function `main`
- calls `Self::Left`
- calls `Self::Right`

## Control flow
- match expressions/pattern selection
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[stable(feature = "core", since = "1.6.0")]`
- crate/item attribute `#[feature(staged_api)]`
- crate/item attribute `#[feature(const_precise_live_drops)]`
- crate/item attribute `#[stable(feature = "rust1", since = "1.0.0")]`
- crate/item attribute `#[rustc_const_stable(feature = "foo", since = "1.0.0")]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
