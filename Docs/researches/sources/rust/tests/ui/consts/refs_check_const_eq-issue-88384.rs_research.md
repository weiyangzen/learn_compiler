# Research: sources/rust/tests/ui/consts/refs_check_const_eq-issue-88384.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `refs_check_const_eq-issue-88384` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 21 lines and item counts of const: 1, fn: 2, struct: 2.

## Important APIs/data structures
- declares `struct CompileTimeSettings`
- declares `struct Foo`
- declares constant `SETTINGS`
- declares function `call_hooks`
- declares function `main`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(fn_traits)]`
- crate/item attribute `#[feature(adt_const_params, unsized_const_params)]`
- crate/item attribute `#[derive(PartialEq, Eq)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
