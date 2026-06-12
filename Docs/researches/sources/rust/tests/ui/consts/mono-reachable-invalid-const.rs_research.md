# Research: sources/rust/tests/ui/consts/mono-reachable-invalid-const.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `mono-reachable-invalid-const` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 22 lines and item counts of const: 1, fn: 2, struct: 1.

## Important APIs/data structures
- declares `struct Bar`
- declares constant `ASSERT`
- declares function `assert`
- declares function `main`
- calls `std::convert::identity`

## Control flow
- conditional evaluation and branch pruning
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `ignore-parallel-frontend post-monomorphization errors`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations

## Test/build signals
- directives: `build-fail`; `ignore-parallel-frontend post-monomorphization errors`
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
