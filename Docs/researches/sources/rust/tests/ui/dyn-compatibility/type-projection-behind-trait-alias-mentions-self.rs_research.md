# Research: sources/rust/tests/ui/dyn-compatibility/type-projection-behind-trait-alias-mentions-self.rs

## Purpose
This UI test checks dyn compatibility/object-safety rules for traits, associated items, `Self` references, receiver forms, and supertrait predicates. The file-specific focus is `type-projection-behind-trait-alias-mentions-self.rs` (type projection behind trait alias mentions self). It carries expected diagnostics such as `ERROR associated type binding in trait object type mentions `Self``.

## Important APIs/Data Structures
- Types/traits/unions: `F`, `G`, `H`.
- Functions/methods: `main`.
- Feature gates: `trait_alias`.
- Expected diagnostics: `ERROR associated type binding in trait object type mentions `Self``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- requires feature gates `trait_alias`.

## Integration Points
- Integrates trait object construction, dyn-compatibility checking, receiver dispatch rules, supertrait elaboration, associated item validation, and diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- dyn-compatibility diagnostics can shift when object-safety rules or trait solver elaboration change.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 18 line(s), so review should focus on the local regression rather than broad project behavior.
