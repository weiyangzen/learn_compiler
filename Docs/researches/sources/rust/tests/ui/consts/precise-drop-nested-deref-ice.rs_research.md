# Research: sources/rust/tests/ui/consts/precise-drop-nested-deref-ice.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `precise-drop-nested-deref-ice` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 15 lines and item counts of fn: 2, impl: 1, struct: 1.

## Important APIs/data structures
- declares `struct Foo`
- declares function `get`
- declares function `main`

## Control flow
- for-loop lowering in const contexts
- heap allocation syntax or boxed values in consts
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(const_precise_live_drops)]`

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
