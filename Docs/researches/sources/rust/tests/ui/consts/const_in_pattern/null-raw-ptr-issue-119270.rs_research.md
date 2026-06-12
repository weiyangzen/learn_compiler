# Research: sources/rust/tests/ui/consts/const_in_pattern/null-raw-ptr-issue-119270.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `null-raw-ptr-issue-119270` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 15 lines and item counts of const: 1, fn: 1, struct: 2.

## Important APIs/data structures
- declares `struct NoDerive`
- declares `struct WrapEmbedded`
- declares constant `WRAP_UNSAFE_EMBEDDED`
- declares function `main`
- calls `std::ptr::null`
- uses macro `assert!`

## Control flow
- match expressions/pattern selection
- short-circuit boolean evaluation
- assertions evaluated at compile time or runtime
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[derive(PartialEq)]`
- compiletest directive `run-pass`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
