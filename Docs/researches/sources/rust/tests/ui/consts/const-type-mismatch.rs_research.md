# Research: sources/rust/tests/ui/consts/const-type-mismatch.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const-type-mismatch` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 11 lines and item counts of const: 4, fn: 1.

## Important APIs/data structures
- declares constant `TEN`
- declares constant `TWELVE`
- declares constant `ALSO_TEN`
- declares function `main`

## Control flow
- match expressions/pattern selection
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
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
