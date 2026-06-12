# Research: sources/rust/tests/ui/consts/const-variant-count.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const-variant-count` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 47 lines and item counts of const: 6, enum: 3, fn: 1, struct: 1.

## Important APIs/data structures
- declares `enum Void`
- declares `enum Foo`
- declares `enum Bar`
- declares `struct Baz`
- declares constant `TEST_VOID`
- declares constant `TEST_FOO`
- declares constant `TEST_BAR`
- declares constant `NO_ICE_STRUCT`
- declares constant `NO_ICE_BOOL`
- declares constant `NO_ICE_PRIM`
- declares function `main`
- imports `std::mem::variant_count`

## Control flow
- enum variant counting in consts
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[allow(dead_code, enum_intrinsics_non_enums)]`
- crate/item attribute `#[feature(variant_count)]`
- crate/item attribute `#[feature(never_type)]`
- compiletest directive `run-pass`
- `use std::mem::variant_count;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
