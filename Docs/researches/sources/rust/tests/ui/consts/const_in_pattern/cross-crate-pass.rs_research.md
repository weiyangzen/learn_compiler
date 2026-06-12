# Research: sources/rust/tests/ui/consts/const_in_pattern/cross-crate-pass.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `cross-crate-pass` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 21 lines and item counts of fn: 1, impl: 1, struct: 1.

## Important APIs/data structures
- declares `struct Defaulted`
- declares function `main`
- imports `consts::CustomEq`
- uses macro `panic!`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- panic paths in compile-time evaluation
- top-level `main` anchors runtime assertions or compiletest reachability

## Dependencies
- compiletest directive `run-pass`
- compiletest directive `aux-build:consts.rs`
- external crate `consts`
- `use consts::CustomEq;`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.
- Auxiliary crate directives make this file a cross-crate test entry point.

## Risks
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- directives: `run-pass`; `aux-build:consts.rs`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
