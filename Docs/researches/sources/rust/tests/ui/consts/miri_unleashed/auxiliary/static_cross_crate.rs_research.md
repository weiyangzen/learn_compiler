# Research: sources/rust/tests/ui/consts/miri_unleashed/auxiliary/static_cross_crate.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `static_cross_crate` to exercise compiler acceptance or rejection around constants, statics, promotion, or const functions. It is a focused Rust source file with 3 lines and item counts of static: 3.

## Important APIs/data structures
- declares static `ZERO`
- declares static `ZERO_REF`
- declares static `OPT_ZERO`

## Control flow
- unsafe operations inside const/static evaluation
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- No nonlocal dependencies are visible in the listed source; it relies on Rust prelude and compiletest defaults.

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `0`
- outcome is inferred from default UI harness conventions and file annotations
- research generation did not invoke `rustc` or compiletest for this file
