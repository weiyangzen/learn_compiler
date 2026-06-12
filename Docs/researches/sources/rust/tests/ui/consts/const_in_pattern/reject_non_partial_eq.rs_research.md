# Research: sources/rust/tests/ui/consts/const_in_pattern/reject_non_partial_eq.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `reject_non_partial_eq` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 32 lines and item counts of const: 2, fn: 1, impl: 2, struct: 3.

## Important APIs/data structures
- declares `struct Structural`
- declares `struct NoPartialEq`
- declares `struct NoDerive`
- declares constant `NO_DERIVE_NONE`
- declares constant `NO_PARTIAL_EQ_NONE`
- declares function `main`
- uses macro `println!`
- uses macro `panic!`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- panic paths in compile-time evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[derive(PartialEq, Eq)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
