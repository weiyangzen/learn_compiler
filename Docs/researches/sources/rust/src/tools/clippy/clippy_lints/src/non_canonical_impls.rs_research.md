# Research: sources/rust/src/tools/clippy/clippy_lints/src/non_canonical_impls.rs

## Purpose
Checks non-canonical `Clone` implementations for `Copy` types and non-canonical `PartialOrd` implementations for `Ord` types.

## Important APIs/data structures
`NonCanonicalImpls` stores `DefId`s for `PartialOrd`, `Ord`, `Clone`, and `Copy`. The local `Trait` enum selects the check path. `IsCanonical` classifies clone bodies as `*self`, `return *self`, or non-canonical.

## Control flow
`check_item` filters trait impls for `Clone` or `PartialOrd`, skips derives, gathers impl methods and bodies, then checks whether the self type also implements `Copy` or `Ord`. Clone checks suggest `{ *self }` or `{ return *self; }` and flag `clone_from`. PartialOrd checks accept `Some(self.cmp(other))` and `.into()` forms, otherwise build a canonical `Some(self.cmp(other))` suggestion.

## Dependencies
Uses trait implementation queries, lang/diagnostic items, HIR impl bodies, `MaybeQPath`, `MaybeDef`, `implements_trait`, `std_or_core`, and the `IMPLICIT_RETURN` lint allow state.

## Integration points
Runs as a late item lint over trait impls and depends on typeck results for method resolution and canonical `cmp` recognition.

## Risks
The lint has known false positives for some `.into()`-like patterns and must handle method name conflicts by sometimes using fully qualified `Ord::cmp`.

## Test/build signals
Tests should cover canonical/non-canonical clone, `clone_from`, explicit returns, implicit-return allow, canonical partial_cmp forms, Rhs mismatch, derived impls, proc macros, and name conflicts.
