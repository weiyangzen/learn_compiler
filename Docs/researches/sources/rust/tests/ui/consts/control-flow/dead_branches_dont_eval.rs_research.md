# Research: sources/rust/tests/ui/consts/control-flow/dead_branches_dont_eval.rs

## Purpose
This UI test targets const control-flow execution and diagnostics, using `dead_branches_dont_eval` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 46 lines and item counts of const: 4, fn: 2, struct: 4.

## Important APIs/data structures
- declares `struct Foo`
- declares `struct Invoke`
- declares `struct S`
- declares `struct ConstIf`
- declares constant `BAR`
- declares constant `FUN`
- declares constant `C`
- declares constant `VAL`
- declares function `bar`
- declares function `main`
- uses macro `panic!`

## Control flow
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- short-circuit boolean evaluation
- panic paths in compile-time evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation

## Dependencies
- compiletest directive `build-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `build-pass`
- inline diagnostic annotations: `0`
- expected to build successfully
- research generation did not invoke `rustc` or compiletest for this file
