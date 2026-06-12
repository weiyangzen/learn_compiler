# Research: sources/rust/tests/ui/enum-discriminant/forbidden-discriminant-kind-impl.rs

## Purpose
This UI test checks enum discriminant type checking, const evaluation, representation constraints, overflow, and invalid references in discriminant values. The file-specific focus is `forbidden-discriminant-kind-impl.rs` (forbidden discriminant kind impl). It carries expected diagnostics such as `ERROR explicit impls for the `DiscriminantKind` trait are not permitted`.

## Important APIs/Data Structures
- Types/traits/unions: `Uninhabited`, `NewType`, `Discriminant`.
- Functions/methods: `main`.
- Impl blocks of interest: `DiscriminantKind for NewType`.
- Feature gates: `discriminant_kind`.
- Expected diagnostics: `ERROR explicit impls for the `DiscriminantKind` trait are not permitted`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- imports `std::marker::DiscriminantKind`.
- requires feature gates `discriminant_kind`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates enum layout rules, const evaluation, discriminant type checking, representation attributes, overflow checking, and diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- const-eval and enum layout changes can alter overflow timing or diagnostic locations.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 14 line(s), so review should focus on the local regression rather than broad project behavior.
