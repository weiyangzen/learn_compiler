# Research: sources/rust/tests/ui/consts/required-consts/collect-in-dead-fn-behind-opaque-type.rs

## Purpose
This UI test targets collection and interpretation of const obligations, using `collect-in-dead-fn-behind-opaque-type` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 38 lines and item counts of const: 1, fn: 3, mod: 1, struct: 1, type: 1.

## Important APIs/data structures
- declares `struct Fail`
- declares `type NotCalledFn`
- declares constant `C`
- declares function `not_called`
- declares function `mk_not_called`
- declares function `main`
- calls `std::mem::transmute`
- uses macro `panic!`

## Control flow
- conditional evaluation and branch pruning
- unsafe operations inside const/static evaluation
- panic paths in compile-time evaluation
- bit reinterpretation and validity checking
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(type_alias_impl_trait)]`
- crate/item attribute `#[inline(never)]`
- crate/item attribute `#[define_opaque(NotCalledFn)]`
- compiletest directive `revisions: noopt opt`
- compiletest directive `ignore-parallel-frontend post-monomorphization errors`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization
- validity/UB expectations are tightly coupled to interpreter rules

## Test/build signals
- directives: `revisions: noopt opt`; `build-fail`; `[noopt] compile-flags: -Copt-level=0`; `[opt] compile-flags: -O`; `ignore-parallel-frontend post-monomorphization errors`
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
