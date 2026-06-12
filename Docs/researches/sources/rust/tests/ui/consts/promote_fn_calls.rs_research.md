# Research: sources/rust/tests/ui/consts/promote_fn_calls.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `promote_fn_calls` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 11 lines and item counts of fn: 1.

## Important APIs/data structures
- declares function `main`
- imports `promotable_const_fn_lib::{foo, Foo}`
- calls `Foo::foo`

## Control flow
- try/desugaring or question-mark propagation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- compiletest directive `build-pass (FIXME(62277): could be check-pass?)`
- compiletest directive `aux-build:promotable_const_fn_lib.rs`
- external crate `promotable_const_fn_lib`
- `use promotable_const_fn_lib::{foo, Foo};`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.
- Auxiliary crate directives make this file a cross-crate test entry point.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `build-pass (FIXME(62277): could be check-pass?)`; `aux-build:promotable_const_fn_lib.rs`
- inline diagnostic annotations: `0`
- expected to build successfully
- research generation did not invoke `rustc` or compiletest for this file
