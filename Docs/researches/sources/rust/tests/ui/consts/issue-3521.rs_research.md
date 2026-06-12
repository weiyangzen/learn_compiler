# Research: sources/rust/tests/ui/consts/issue-3521.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `issue-3521` to exercise successful execution, expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 13 lines and item counts of enum: 1, fn: 1.

## Important APIs/data structures
- declares `enum Stuff`
- declares function `main`
- uses macro `println!`

## Control flow
- try/desugaring or question-mark propagation
- top-level `main` anchors runtime assertions or compiletest reachability
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[allow(non_upper_case_globals)]`
- crate/item attribute `#[derive(Debug)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations

## Test/build signals
- directives: `run-rustfix`
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
