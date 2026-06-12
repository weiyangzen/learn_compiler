# Research: sources/rust/tests/ui/consts/const_in_pattern/cross-crate-fail.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `cross-crate-fail` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 21 lines and item counts of fn: 1, impl: 1, struct: 1.

## Important APIs/data structures
- declares `struct Defaulted`
- declares function `main`
- uses macro `panic!`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- panic paths in compile-time evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `aux-build:consts.rs`
- external crate `consts`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.
- Auxiliary crate directives make this file a cross-crate test entry point.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- directives: `aux-build:consts.rs`
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
