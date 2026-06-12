# Research: sources/rust/src/tools/clippy/clippy_lints/src/trait_bounds.rs

## Purpose
Implements `TRAIT_DUPLICATION_IN_BOUNDS` and `TYPE_REPETITION_IN_BOUNDS`. It detects duplicate trait bounds and repeated where predicates that could be combined.

## Important APIs/Data Structures
`TraitBounds` stores `max_trait_bounds` and MSRV. `SpanlessTy` hashes/equates bounded types without spans. `ComparableTraitRef` hashes/equates trait refs by resolved path and modifiers. `rollup_traits` deduplicates bounds while preserving order for suggestions.

## Control Flow
`check_generics` runs type-repetition and trait-duplication checks. Type repetition groups where predicates by bounded type and emits a help message combining bounds. Trait duplication compares where-clause bounds with inline generic bounds and uses `rollup_traits` to lint repeated traits within one bound list. `check_item` handles supertrait bounds, and `check_trait_item` catches trait-item `Self` bounds already present on the trait. `check_ty` handles duplicate trait objects behind references.

## Dependencies
Uses Clippy spanless equality/hash utilities, MSRV for `?Sized` where-bound combination, proc macro detection, rustc HIR generics/predicates/types, and itertools for joined suggestions.

## Integration Points
Late lint over generics, items, trait items, and type nodes. The config cap `max_trait_bounds` limits work/noise for large bound lists.

## Risks
Combining bounds can be illegal for older MSRVs in `?Sized` cases, so `cannot_combine_maybe_bound` is important. Spanless matching by resolution avoids path alias noise but depends on correct HIR resolution.

## Test/Build Signals
Tests should cover inline duplicates, where-clause duplicates, inline-vs-where duplication, repeated types in where clauses, supertraits, trait item `Self` bounds, trait objects, proc macros, MSRV `?Sized`, and configured maximum bound count.
