# Research: sources/rust/tests/ui/dyn-compatibility/by-value-self-use.rs

## Purpose
This UI test checks dyn compatibility/object-safety rules for traits, associated items, `Self` references, receiver forms, and supertrait predicates. The file-specific focus is `by-value-self-use.rs` (by value self use). It carries expected diagnostics such as `ERROR cannot move a value of type `dyn Bar``.

## Important APIs/Data Structures
- Types/traits/unions: `Bar`, `Baz`.
- Functions/methods: `bar`, `baz`, `use_bar`, `main`.
- Feature gates: `rustc_attrs`.
- Expected diagnostics: `ERROR cannot move a value of type `dyn Bar``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- requires feature gates `rustc_attrs`.

## Integration Points
- Integrates trait object construction, dyn-compatibility checking, receiver dispatch rules, supertrait elaboration, associated item validation, and diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- dyn-compatibility diagnostics can shift when object-safety rules or trait solver elaboration change.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 18 line(s), so review should focus on the local regression rather than broad project behavior.
