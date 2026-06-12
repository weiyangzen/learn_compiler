# Research: sources/rust/tests/ui/dyn-compatibility/avoid-ice-on-warning-3.rs

## Purpose
This UI test checks dyn compatibility/object-safety rules for traits, associated items, `Self` references, receiver forms, and supertrait predicates. The file-specific focus is `avoid-ice-on-warning-3.rs` (avoid ice on warning 3).

## Important APIs/Data Structures
- Types/traits/unions: `B`, `A`.
- Functions/methods: `main`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates trait object construction, dyn-compatibility checking, receiver dispatch rules, supertrait elaboration, associated item validation, and diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.

## Risks
- dyn-compatibility diagnostics can shift when object-safety rules or trait solver elaboration change.

## Test/Build Signals
- Compiletest directives visible in the source: `revisions: old new`, `[old] edition:2015`, `[new] edition:2021`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 24 line(s), so review should focus on the local regression rather than broad project behavior.
