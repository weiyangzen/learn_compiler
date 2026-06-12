# Research: sources/rust/tests/ui/consts/min_const_fn/bad_const_fn_body_ice.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `bad_const_fn_body_ice` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 7 lines and item counts of fn: 2.

## Important APIs/data structures
- declares function `foo`
- declares function `main`
- uses macro `vec!`

## Control flow
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- No nonlocal dependencies are visible in the listed source; it relies on Rust prelude and compiletest defaults.

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 2 inline expected-error annotations

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `2`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
