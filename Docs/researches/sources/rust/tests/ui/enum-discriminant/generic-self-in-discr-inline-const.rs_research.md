# Research: sources/rust/tests/ui/enum-discriminant/generic-self-in-discr-inline-const.rs

## Purpose
This UI test checks enum discriminant type checking, const evaluation, representation constraints, overflow, and invalid references in discriminant values. The file-specific focus is `generic-self-in-discr-inline-const.rs` (generic self in discr inline const). It carries expected diagnostics such as `ERROR generic `Self` types are not permitted in enum discriminant values`.

## Important APIs/Data Structures
- Types/traits/unions: `What`.
- Functions/methods: `main`.
- Feature gates: `sized_hierarchy`.
- Attributes/directives in code: `repr`.
- Expected diagnostics: `ERROR generic `Self` types are not permitted in enum discriminant values`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- imports `std::marker::PointeeSized`.
- requires feature gates `sized_hierarchy`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates enum layout rules, const evaluation, discriminant type checking, representation attributes, overflow checking, and diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- const-eval and enum layout changes can alter overflow timing or diagnostic locations.

## Test/Build Signals
- Compiletest directives visible in the source: `check-fail`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 17 line(s), so review should focus on the local regression rather than broad project behavior.
