# Research: sources/rust/tests/ui/dyn-compatibility/supertrait-mentions-Self.rs

## Purpose
This UI test checks dyn compatibility/object-safety rules for traits, associated items, `Self` references, receiver forms, and supertrait predicates. The file-specific focus is `supertrait-mentions-Self.rs` (supertrait mentions Self). It carries expected diagnostics such as `ERROR the size for values of type `Self` cannot be known`, `ERROR E0038`.

## Important APIs/Data Structures
- Types/traits/unions: `Bar`, `Baz`.
- Functions/methods: `bar`, `make_bar`, `make_baz`, `main`.
- Expected diagnostics: `ERROR the size for values of type `Self` cannot be known`, `ERROR E0038`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 2 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates trait object construction, dyn-compatibility checking, receiver dispatch rules, supertrait elaboration, associated item validation, and diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- dyn-compatibility diagnostics can shift when object-safety rules or trait solver elaboration change.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 2 marker(s) are present.
- The source has 22 line(s), so review should focus on the local regression rather than broad project behavior.
