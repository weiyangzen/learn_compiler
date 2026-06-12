# Research: sources/rust/tests/ui/consts/non-const-value-in-const-pat-binding.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `non-const-value-in-const-pat-binding` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 24 lines and item counts of const: 3, fn: 4.

## Important APIs/data structures
- declares function `if_let_binding`
- declares function `while_let_binding`
- declares function `let_else_binding`
- declares function `main`

## Control flow
- while loops during const evaluation
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- top-level `main` anchors runtime assertions or compiletest reachability
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- No nonlocal dependencies are visible in the listed source; it relies on Rust prelude and compiletest defaults.

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 3 inline expected-error annotations

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `3`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
