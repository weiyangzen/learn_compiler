# Research: sources/rust/tests/ui/consts/const_fn_return_nested_fn_ptr.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const_fn_return_nested_fn_ptr` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 10 lines and item counts of fn: 1.

## Important APIs/data structures
- declares function `main`
- calls `const_fn_lib::bar`
- calls `const_fn_lib::bar_inlined`
- calls `const_fn_lib::bar_inlined_always`

## Control flow
- try/desugaring or question-mark propagation
- top-level `main` anchors runtime assertions or compiletest reachability

## Dependencies
- compiletest directive `build-pass (FIXME(62277): could be check-pass?)`
- compiletest directive `aux-build:const_fn_lib.rs`
- external crate `const_fn_lib`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.
- Auxiliary crate directives make this file a cross-crate test entry point.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `build-pass (FIXME(62277): could be check-pass?)`; `aux-build:const_fn_lib.rs`
- inline diagnostic annotations: `0`
- expected to build successfully
- research generation did not invoke `rustc` or compiletest for this file
