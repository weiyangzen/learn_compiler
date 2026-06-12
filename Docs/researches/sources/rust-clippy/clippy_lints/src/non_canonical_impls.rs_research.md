# Research: sources/rust-clippy/clippy_lints/src/non_canonical_impls.rs

## Purpose
Checks canonical relationships between paired traits: `Clone` on `Copy` types should return `*self`, and `PartialOrd` on `Ord` types should delegate to `cmp`.

## Important APIs/Data Structures
`NonCanonicalImpls` caches `DefId`s for `PartialOrd`, `Ord`, `Clone`, and `Copy`. `Trait` selects the active analysis. Helpers include `is_canonical_clone_body`, `expr_is_cmp`, and `self_cmp_call`.

## Control Flow
`check_item` handles non-derived impls of `Clone` or `PartialOrd`. For `Clone`, it verifies the self type implements `Copy`, checks `clone` body shape, and warns about `clone_from`. For `PartialOrd`, it requires `Self == Rhs`, existing `Ord`, finds `partial_cmp`, accepts `Some(self.cmp(other))` or `.into()` patterns, and otherwise suggests a canonical body, using fully qualified `Ord::cmp` when needed.

## Dependencies
Uses HIR impls/bodies, trait implementation queries, lang/diagnostic items, `std_or_core`, lint allowance for `IMPLICIT_RETURN`, and typeck result resolution.

## Integration Points
Coordinates with `implicit_return` to avoid contradictory clone suggestions.

## Risks
Body-shape matching is syntactic and intentionally misses equivalent forms. Fully qualified cmp suggestions depend on receiver binding availability.

## Test/Build Signals
Tests should cover derived impls, `clone_from`, explicit returns, allowed `.into()`, generic `PartialOrd<Rhs>`, fully qualified cmp, macro-generated impls, and rustfix suggestions.
