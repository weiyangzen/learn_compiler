# Research: sources/rust/tests/ui/enum-discriminant/actually_not_an_enum-discriminant.rs

## Purpose
This UI test checks enum discriminant type checking, const evaluation, representation constraints, overflow, and invalid references in discriminant values. The file-specific focus is `actually_not_an_enum-discriminant.rs` (actually not an enum discriminant).

## Important APIs/Data Structures
- Types/traits/unions: `Zst`, `Struct`, `Union`.
- Functions/methods: `check`, `generic`, `main`.
- Feature gates: `core_intrinsics`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.
- Runtime validation includes assertions or panics such as `assert_eq!(v, 0)`.

## Dependencies
- imports `std::intrinsics::discriminant_value`.
- requires feature gates `core_intrinsics`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates enum layout rules, const evaluation, discriminant type checking, representation attributes, overflow checking, and diagnostics.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- const-eval and enum layout changes can alter overflow timing or diagnostic locations.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`.
- A successful compile and run is the main pass signal.
- The source has 49 line(s), so review should focus on the local regression rather than broad project behavior.
