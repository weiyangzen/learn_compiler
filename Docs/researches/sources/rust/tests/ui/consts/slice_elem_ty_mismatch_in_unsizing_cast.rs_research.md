# Research: sources/rust/tests/ui/consts/slice_elem_ty_mismatch_in_unsizing_cast.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `slice_elem_ty_mismatch_in_unsizing_cast` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 4 lines and item counts of const: 1, fn: 1.

## Important APIs/data structures
- declares constant `FOO`
- declares function `main`

## Control flow
- unsafe operations inside const/static evaluation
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
- diagnostic-sensitive test with 1 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
