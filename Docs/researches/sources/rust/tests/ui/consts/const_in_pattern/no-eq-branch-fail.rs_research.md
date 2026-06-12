# Research: sources/rust/tests/ui/consts/const_in_pattern/no-eq-branch-fail.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `no-eq-branch-fail` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 22 lines and item counts of const: 1, enum: 1, fn: 1, struct: 1.

## Important APIs/data structures
- declares `struct NoEq`
- declares `enum Foo`
- declares constant `BAR_BAZ`
- declares function `main`
- calls `Foo::Qux`
- uses macro `panic!`

## Control flow
- match expressions/pattern selection
- conditional evaluation and branch pruning
- panic paths in compile-time evaluation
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
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
