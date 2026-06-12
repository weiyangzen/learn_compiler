# Research: sources/rust/tests/ui/consts/enclosing-scope-rule.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `enclosing-scope-rule` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 16 lines and item counts of const: 2, fn: 1, struct: 1.

## Important APIs/data structures
- declares `struct Gen`
- declares constant `C`
- declares constant `V`
- declares function `main`
- calls `Vec::new`

## Control flow
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- compiletest directive `build-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- directives: `build-pass`
- inline diagnostic annotations: `0`
- outcome is inferred from default UI harness conventions and file annotations
- research generation did not invoke `rustc` or compiletest for this file
