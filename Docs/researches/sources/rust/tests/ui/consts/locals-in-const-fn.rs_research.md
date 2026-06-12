# Research: sources/rust/tests/ui/consts/locals-in-const-fn.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `locals-in-const-fn` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 35 lines and item counts of fn: 4, static: 3.

## Important APIs/data structures
- declares static `FOO`
- declares static `BAR`
- declares static `BOO`
- declares function `foo`
- declares function `bar`
- declares function `boo`
- declares function `main`
- uses macro `assert!`

## Control flow
- assertions evaluated at compile time or runtime
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- compiletest directive `run-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
