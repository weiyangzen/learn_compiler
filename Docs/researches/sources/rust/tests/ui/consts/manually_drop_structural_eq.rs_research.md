# Research: sources/rust/tests/ui/consts/manually_drop_structural_eq.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `manually_drop_structural_eq` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 16 lines and item counts of const: 1, fn: 1.

## Important APIs/data structures
- declares constant `X`
- declares function `main`
- imports `std::mem::ManuallyDrop`
- calls `ManuallyDrop::new`
- uses macro `println!`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- manual drop semantics in const validation
- destructor eligibility in const contexts
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- compiletest directive `check-pass`
- `use std::mem::ManuallyDrop;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- structural-match and equality derivation rules are a key compatibility surface
- drop elaboration and precise live-drop analysis can affect the outcome

## Test/build signals
- directives: `check-pass`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
