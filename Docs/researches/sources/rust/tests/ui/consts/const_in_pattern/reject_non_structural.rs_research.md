# Research: sources/rust/tests/ui/consts/const_in_pattern/reject_non_structural.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `reject_non_structural` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 110 lines and item counts of const: 10, enum: 1, fn: 1, impl: 5, struct: 3, trait: 1, type: 1.

## Important APIs/data structures
- declares `struct NoPartialEq`
- declares `struct NoDerive`
- declares `type OND`
- declares `struct TrivialEq`
- declares `enum Derive`
- declares `trait Trait`
- declares constant `ENUM`
- declares constant `FIELD`
- declares constant `NO_DERIVE_SOME`
- declares constant `INDIRECT`
- declares constant `TUPLE`
- declares constant `TYPE_ASCRIPTION`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- panic paths in compile-time evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(type_ascription)]`
- crate/item attribute `#[derive(Copy, Clone, Debug)]`
- crate/item attribute `#[derive(PartialEq, Eq, Debug)]`
- compiletest directive `compile-flags: -Zdeduplicate-diagnostics=yes`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 50 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- directives: `compile-flags: -Zdeduplicate-diagnostics=yes`
- inline diagnostic annotations: `50`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
