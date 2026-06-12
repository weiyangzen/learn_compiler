# Research: sources/rust/tests/ui/dyn-compatibility/metasized.rs

## Purpose
This UI test checks dyn compatibility/object-safety rules for traits, associated items, `Self` references, receiver forms, and supertrait predicates. The file-specific focus is `metasized.rs` (metasized).

## Important APIs/Data Structures
- Types/traits/unions: `Foo`.
- Functions/methods: `unsize_sized`, `unsize_subtrait`, `main`.
- Impl blocks of interest: `Foo for T`.
- Feature gates: `sized_hierarchy`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.

## Dependencies
- imports `std::marker::MetaSized`.
- requires feature gates `sized_hierarchy`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates trait object construction, dyn-compatibility checking, receiver dispatch rules, supertrait elaboration, associated item validation, and diagnostics.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- dyn-compatibility diagnostics can shift when object-safety rules or trait solver elaboration change.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`.
- A successful compile and run is the main pass signal.
- The source has 25 line(s), so review should focus on the local regression rather than broad project behavior.
