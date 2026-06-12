# Research: sources/rust-clippy/clippy_lints/src/derive/derive_partial_eq_without_eq.rs

## Purpose
This file implements the helper check for `DERIVE_PARTIAL_EQ_WITHOUT_EQ`. It suggests deriving `Eq` when a public type derives `PartialEq`, all fields can satisfy `Eq`, and the type does not already implement `Eq`.

## Important APIs and Data Structures
- `check(cx, span, trait_ref, ty, adt_hir_id)` is the parent-called entry point.
- `ty_implements_eq_trait` checks for existing non-blanket `Eq` impls.
- `typing_env_for_derived_eq` builds a `TypingEnv` with added `Eq` bounds for generic type parameters that do not already have them.

## Control Flow
The check requires an ADT type, public visibility, a current trait ref to `PartialEq`, no `non_exhaustive` attribute, no existing `Eq` impl, and access to the `Eq` diagnostic item. It constructs the same kind of parameter environment a derived `Eq` implementation would need, then verifies all fields implement `Eq` under that environment. If so, it suggests changing the derive list from `PartialEq` to `PartialEq, Eq` at the macro call site.

## Dependencies
The file uses Clippy diagnostics, non-exhaustive detection, and `implements_trait_with_env`. Rustc dependencies include HIR trait refs and IDs, visibility, ADT fields, generic parameter definitions, predicates, trait predicates, param environments, typing environments, and symbols.

## Integration Points
This is a helper under the `derive` module, importing `DERIVE_PARTIAL_EQ_WITHOUT_EQ` from its parent. The parent derive lint passes in the derive span, trait reference, resolved type, and ADT HIR ID.

## Risks
Generic predicate modeling is subtle. The helper adds missing `Eq` bounds to type parameters to mirror derive behavior, but associated types, projections, or unusual where-clauses could still be complex. Public visibility and non-exhaustive checks limit API-breaking suggestions.

## Test and Build Signals
Tests should cover public and private types, non-exhaustive types, existing `Eq` impls, fields that do and do not implement `Eq`, generic types with and without existing bounds, and derive macro span suggestions. Build signals include rustc predicate, typing environment, and generic parameter API changes.
