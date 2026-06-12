# Research: sources/rust/tests/ui/consts/ice-zst-static-access.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `ice-zst-static-access` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 32 lines and item counts of fn: 2, static: 3, struct: 1.

## Important APIs/data structures
- declares `struct Glfw`
- declares static `GLFW`
- declares static `_dispatch_queue_attr_concurrent`
- declares static `DISPATCH_QUEUE_CONCURRENT`
- declares function `new`
- declares function `main`
- uses macro `todo!`

## Control flow
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[derive(Copy, Clone)]`
- compiletest directive `check-pass`
- foreign `extern` block

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `check-pass`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
