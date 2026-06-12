# Research: sources/rust/tests/ui/consts/required-consts/collect-in-dead-fnptr-in-const.rs

## Purpose
This UI test targets collection and interpretation of const obligations, using `collect-in-dead-fnptr-in-const` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 34 lines and item counts of const: 2, fn: 3, struct: 1.

## Important APIs/data structures
- declares `struct Late`
- declares constant `FAIL`
- declares constant `FNPTR`
- declares function `not_called`
- declares function `called`
- declares function `main`
- uses macro `panic!`

## Control flow
- conditional evaluation and branch pruning
- short-circuit boolean evaluation
- panic paths in compile-time evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[inline(never)]`
- compiletest directive `revisions: noopt opt`
- compiletest directive `ignore-parallel-frontend post-monomorphization errors`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations

## Test/build signals
- directives: `revisions: noopt opt`; `build-fail`; `[noopt] compile-flags: -Copt-level=0`; `[opt] compile-flags: -O`; `ignore-parallel-frontend post-monomorphization errors`
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
