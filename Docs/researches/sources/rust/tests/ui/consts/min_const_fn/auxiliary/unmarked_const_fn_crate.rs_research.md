# Research: sources/rust/tests/ui/consts/min_const_fn/auxiliary/unmarked_const_fn_crate.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `unmarked_const_fn_crate` to exercise compiler acceptance or rejection around constants, statics, promotion, or const functions. It is a focused Rust source file with 1 lines and item counts of fn: 1.

## Important APIs/data structures
- declares function `just_a_fn`

## Control flow
- const functions are evaluated or type-checked for const-call eligibility

## Dependencies
- No nonlocal dependencies are visible in the listed source; it relies on Rust prelude and compiletest defaults.

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `0`
- outcome is inferred from default UI harness conventions and file annotations
- research generation did not invoke `rustc` or compiletest for this file
