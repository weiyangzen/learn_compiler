# Research: sources/rust/tests/ui/enum-discriminant/discr-foreign.rs

## Purpose
This UI test checks enum discriminant type checking, const evaluation, representation constraints, overflow, and invalid references in discriminant values. The file-specific focus is `discr-foreign.rs` (discr foreign).

## Important APIs/Data Structures
- Functions/methods: `main`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Pattern matching/conditional binding is part of the path under test, so binding modes and temporary scopes matter.

## Dependencies
- declares extern crates `discr_foreign_dep`.
- compiletest auxiliary directives: `aux-build:discr-foreign-dep.rs`.

## Integration Points
- Integrates enum layout rules, const evaluation, discriminant type checking, representation attributes, overflow checking, and diagnostics.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- const-eval and enum layout changes can alter overflow timing or diagnostic locations.

## Test/Build Signals
- Compiletest directives visible in the source: `aux-build:discr-foreign-dep.rs`, `build-pass`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 11 line(s), so review should focus on the local regression rather than broad project behavior.
