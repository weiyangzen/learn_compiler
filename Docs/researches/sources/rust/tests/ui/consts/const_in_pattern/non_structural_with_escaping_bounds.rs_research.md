# Research: sources/rust/tests/ui/consts/const_in_pattern/non_structural_with_escaping_bounds.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `non_structural_with_escaping_bounds` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 15 lines and item counts of const: 1, enum: 1, fn: 1.

## Important APIs/data structures
- declares `enum O`
- declares constant `C`
- declares function `main`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- try/desugaring or question-mark propagation
- heap allocation syntax or boxed values in consts
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(structural_match)]`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
