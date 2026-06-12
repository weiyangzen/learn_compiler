# Research: sources/rust/tests/ui/consts/const_in_pattern/suggest_equality_comparison_instead_of_pattern_matching.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `suggest_equality_comparison_instead_of_pattern_matching` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 50 lines and item counts of const: 3, fn: 4, impl: 1, mod: 2, struct: 2.

## Important APIs/data structures
- declares `struct S`
- declares constant `C`
- declares constant `V`
- declares function `eq`
- declares function `foo`
- declares function `main`
- calls `Vec::new`
- uses macro `vec!`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- short-circuit boolean evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `edition:2024`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 14 inline expected-error annotations
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- directives: `edition:2024`
- inline diagnostic annotations: `14`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
