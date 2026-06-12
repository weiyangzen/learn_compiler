# Research: sources/rust/tests/ui/consts/const_in_pattern/issue-34784-match-on-non-int-raw-ptr.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `issue-34784-match-on-non-int-raw-ptr` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 35 lines and item counts of const: 4, fn: 3.

## Important APIs/data structures
- declares constant `C`
- declares constant `C_INNER`
- declares constant `D`
- declares constant `STR`
- declares function `foo`
- declares function `foo2`
- declares function `main`

## Control flow
- match expressions/pattern selection
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[allow(dead_code)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 4 inline expected-error annotations

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `4`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
