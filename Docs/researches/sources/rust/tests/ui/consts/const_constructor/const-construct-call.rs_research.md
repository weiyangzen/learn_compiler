# Research: sources/rust/tests/ui/consts/const_constructor/const-construct-call.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const-construct-call` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 110 lines and item counts of const: 4, enum: 2, fn: 5, struct: 1, type: 2.

## Important APIs/data structures
- declares `type ExternalType`
- declares `enum LocalOption`
- declares `enum LocalResult`
- declares `struct LocalAssertUnwindSafe`
- declares `type LocalType`
- declares constant `CALL_EXTERNAL_CONSTRUCTORS_IN_LOCAL_VARS`
- declares constant `CALL_EXTERNAL_CONSTRUCTORS_IN_TEMPS`
- declares constant `CALL_LOCAL_CONSTRUCTORS_IN_LOCAL_VARS`
- declares constant `CALL_LOCAL_CONSTRUCTORS_IN_TEMPS`
- declares function `call_external_constructors_in_local_vars`
- declares function `call_external_constructors_in_temps`
- declares function `call_local_constructors_in_local_vars`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[derive(Debug, PartialEq)]`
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
