# Research: sources/rust/tests/ui/consts/promote_fn_calls_std.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `promote_fn_calls_std` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 29 lines and item counts of fn: 1.

## Important APIs/data structures
- declares function `main`
- calls `u8::max_value`
- calls `u16::max_value`
- calls `u32::max_value`
- calls `u64::max_value`
- calls `u128::max_value`
- calls `usize::max_value`
- calls `u8::min_value`
- calls `u16::min_value`

## Control flow
- conditional evaluation and branch pruning
- try/desugaring or question-mark propagation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[allow(deprecated, deprecated_in_future)]`
- compiletest directive `build-pass (FIXME(62277): could be check-pass?)`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `build-pass (FIXME(62277): could be check-pass?)`
- inline diagnostic annotations: `0`
- expected to build successfully
- research generation did not invoke `rustc` or compiletest for this file
