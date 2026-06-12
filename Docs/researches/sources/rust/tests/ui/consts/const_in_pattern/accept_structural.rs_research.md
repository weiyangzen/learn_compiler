# Research: sources/rust/tests/ui/consts/const_in_pattern/accept_structural.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `accept_structural` to exercise successful execution around constants, statics, promotion, or const functions. It is a focused Rust source file with 80 lines and item counts of const: 14, enum: 1, fn: 2, impl: 4, struct: 2, trait: 1, type: 1.

## Important APIs/data structures
- declares `struct NoPartialEq`
- declares `struct NoDerive`
- declares `type OND`
- declares `enum CLike`
- declares `trait Trait`
- declares constant `FIELD1`
- declares constant `FIELD2`
- declares constant `ONE_CAST`
- declares constant `NO_DERIVE_NONE`
- declares constant `INDIRECT`
- declares constant `TUPLE`
- declares constant `TYPE_ASCRIPTION`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- panic paths in compile-time evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[allow(non_local_definitions)]`
- crate/item attribute `#[feature(type_ascription)]`
- crate/item attribute `#[derive(Copy, Clone, Debug)]`
- compiletest directive `run-pass`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- feature-gated or revisioned behavior may shift with language stabilization
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- directives: `run-pass`
- inline diagnostic annotations: `0`
- expected to compile and run successfully under compiletest
- research generation did not invoke `rustc` or compiletest for this file
