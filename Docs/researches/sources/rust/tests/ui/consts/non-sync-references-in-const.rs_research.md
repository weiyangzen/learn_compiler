# Research: sources/rust/tests/ui/consts/non-sync-references-in-const.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `non-sync-references-in-const` to exercise successful checking/building, a known compiler bug regression around constants, statics, promotion, or const functions. It is a focused Rust source file with 38 lines and item counts of fn: 3, struct: 2.

## Important APIs/data structures
- declares `struct Foo`
- declares `struct Wrapper`
- declares function `_assert_sync`
- declares function `inspect`
- declares function `main`
- calls `std::thread::current`
- calls `std::thread::spawn`
- uses macro `println!`

## Control flow
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[allow(dead_code)]`
- crate/item attribute `#[derive(Debug)]`
- compiletest directive `check-pass`
- compiletest directive `known-bug: #49206`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve

## Test/build signals
- directives: `check-pass`; `known-bug: #49206`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
