# Research: sources/rust/src/tools/clippy/clippy_lints/src/derive/derive_partial_eq_without_eq.rs

## Purpose
This helper implements `DERIVE_PARTIAL_EQ_WITHOUT_EQ`, warning when a public type derives `PartialEq`, all fields can satisfy `Eq`, but the type does not implement or derive `Eq`.

## Important APIs/Data Structures
The main API is `pub(super) fn check`. Helpers `ty_implements_eq_trait` and `typing_env_for_derived_eq` determine whether `Eq` is already implemented and build a typing environment that mirrors the generic bounds a derived `Eq` impl would require.

## Control Flow
The check confirms the self type is a public ADT, the current derived trait is `PartialEq`, the type is not non-exhaustive, and no existing non-blanket `Eq` impl is present. It then verifies every field implements `Eq` under the synthesized typing environment and suggests adding `Eq` to the derive list at the outer expansion call site.

## Dependencies
It depends on rustc type predicates, generics, `ParamEnv`/`TypingEnv`, trait satisfaction via `implements_trait_with_env`, diagnostic items for `Eq` and `PartialEq`, and Clippy's non-exhaustive helper.

## Integration Points
`derive/mod.rs` calls this helper only for automatically derived impls, so it analyzes derive-generated `PartialEq` implementations rather than arbitrary manual impls.

## Risks
Generic bound synthesis must match derived `Eq` closely enough to avoid bad suggestions. Visibility and non-exhaustive filtering prevent public API surprises, but private-field semantics and complex predicates can still be subtle.

## Test/Build Signals
Tests should cover public/private types, non-exhaustive ADTs, field types with and without `Eq`, generic fields needing added bounds, existing `Eq` impls, and suggestion spans for single and multi-trait derive attributes.
