# Research: sources/rust/tests/ui/consts/non-const-value-in-const-irrefutable-pat-binding.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `non-const-value-in-const-irrefutable-pat-binding` to exercise a known compiler bug regression around constants, statics, promotion, or const functions. It is a focused Rust source file with 13 lines and item counts of const: 1, fn: 2.

## Important APIs/data structures
- declares function `irrefutable_if_let_binding`
- declares function `main`

## Control flow
- conditional evaluation and branch pruning
- top-level `main` anchors runtime assertions or compiletest reachability

## Dependencies
- compiletest directive `known-bug: #152831`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `known-bug: #152831`
- inline diagnostic annotations: `0`
- outcome is inferred from default UI harness conventions and file annotations
- research generation did not invoke `rustc` or compiletest for this file
