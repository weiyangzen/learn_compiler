# Research: sources/rust/tests/ui/consts/precise-drop-with-coverage.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `precise-drop-with-coverage` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 16 lines and item counts of fn: 1.

## Important APIs/data structures
- declares function `transpose`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- const functions are evaluated or type-checked for const-call eligibility

## Dependencies
- crate/item attribute `#[feature(const_precise_live_drops)]`
- crate/item attribute `#[inline]`
- compiletest directive `check-pass`
- compiletest directive `compile-flags: --crate-type=lib -Cinstrument-coverage  -Zno-profiler-runtime`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- directives: `check-pass`; `compile-flags: --crate-type=lib -Cinstrument-coverage  -Zno-profiler-runtime`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
