# Research: sources/rust/tests/ui/consts/required-consts/collect-in-dead-forget.rs

## Purpose
This UI test targets collection and interpretation of const obligations, using `collect-in-dead-forget` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 32 lines and item counts of const: 1, fn: 3, struct: 1.

## Important APIs/data structures
- declares `struct Fail`
- declares constant `C`
- declares function `drop`
- declares function `called`
- declares function `main`
- calls `std::mem::forget`
- uses macro `panic!`

## Control flow
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- panic paths in compile-time evaluation
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[inline(never)]`
- compiletest directive `revisions: noopt opt`
- compiletest directive `build-pass`
- compiletest directive `ignore-parallel-frontend post-monomorphization errors`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- directives: `revisions: noopt opt`; `build-pass`; `[noopt] compile-flags: -Copt-level=0`; `[opt] compile-flags: -O`; `ignore-parallel-frontend post-monomorphization errors`
- inline diagnostic annotations: `0`
- outcome is inferred from default UI harness conventions and file annotations
- research generation did not invoke `rustc` or compiletest for this file
