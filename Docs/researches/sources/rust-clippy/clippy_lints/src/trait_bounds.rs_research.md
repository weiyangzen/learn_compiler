# Research: sources/rust-clippy/clippy_lints/src/trait_bounds.rs

## Purpose
Implements `TRAIT_DUPLICATION_IN_BOUNDS` and `TYPE_REPETITION_IN_BOUNDS`. It finds repeated trait bounds and where-clause predicates that can be removed or combined for readability.

## Important APIs/Data Structures
`TraitBounds` stores `max_trait_bounds` and `Msrv`. `SpanlessTy` compares bounded types ignoring spans. `ComparableTraitRef` compares trait refs and bound modifiers by resolution. `rollup_traits` deduplicates trait bounds while preserving source order.

## Control Flow
`check_generics` runs type-repetition checks and trait-duplication checks for generic declarations. `check_item` handles trait self-bounds like `trait Foo: Display + Display`. `check_trait_item` checks trait methods whose `Self` bounds duplicate the enclosing trait declaration. `check_ty` deduplicates repeated trait object bounds. `check_type_repetition` groups where predicates by repeated bounded type and suggests combining bounds. `check_trait_bound_duplication` compares inline generic bounds with where-clause bounds.

## Dependencies
The lint depends on HIR generics, where predicates, trait refs, trait object types, source snippets, MSRV `MAYBE_BOUND_IN_WHERE`, Clippy spanless equality/hash utilities, proc-macro checks, and deterministic maps/sets.

## Integration Points
It integrates with Clippy configuration: `max_trait_bounds` limits repetition reporting for large bound lists, and MSRV prevents invalid `T: X + ?Sized` combinations on older Rust versions.

## Risks
Spanless comparison by resolution is robust for aliases/imports but suggestions may still be `MaybeIncorrect` when source text is complex. The lint must avoid `impl Trait` predicates and proc-macro-generated types to prevent noisy or unfixable reports.

## Test/Build Signals
No inline tests are present. UI tests should cover inline-vs-where duplication, duplicate bounds within a list, trait self-bounds, trait object duplicates, repeated where types, `?Sized` MSRV behavior, max-bound limits, and proc-macro exclusions.
