# Research: sources/rust/tests/ui/consts/control-flow/single_variant_match_ice.rs

## Purpose
This UI test targets const control-flow execution and diagnostics, using `single_variant_match_ice` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 25 lines and item counts of const: 2, enum: 1, fn: 2, impl: 1.

## Important APIs/data structures
- declares `enum Foo`
- declares constant `FOO`
- declares constant `BAR`
- declares function `as_val`
- declares function `main`
- imports `self::Foo::*`

## Control flow
- match expressions/pattern selection
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation

## Dependencies
- compiletest directive `check-pass`
- `use self::Foo::*;`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- Low local complexity; main risk is accidental drift between this source and its UI expectations.

## Test/build signals
- directives: `check-pass`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
