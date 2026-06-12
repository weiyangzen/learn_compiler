# Research: sources/rust/tests/ui/consts/packed_pattern2.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `packed_pattern2` to exercise successful execution, expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 27 lines and item counts of const: 1, fn: 1, struct: 2.

## Important APIs/data structures
- declares `struct Foo`
- declares `struct Bar`
- declares constant `FOO`
- declares function `main`
- uses macro `unreachable!`

## Control flow
- match expressions/pattern selection
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[derive(PartialEq, Eq, Copy, Clone)]`
- crate/item attribute `#[repr(packed)]`
- crate/item attribute `#[repr(align(2))]`
- compiletest directive `run-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `1`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
