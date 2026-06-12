# Research: sources/rust/compiler/rustc_hir_analysis/src/coherence/inherent_impls_overlap.rs

## Purpose

`inherent_impls_overlap.rs` checks inherent impls for duplicate associated item definitions. It reports duplicates inside a single impl and overlapping impl pairs that define items with the same hygienic identifier and namespace for types that can overlap.

## Important APIs/Data Structures

- `crate_inherent_impls_overlap_check(tcx, ())` is the crate-level query entry.
- `InherentOverlapChecker` owns `TyCtxt` and performs per-item overlap validation.
- `impls_have_common_items`, `compare_hygienically`, `check_for_duplicate_items_in_impl`, `check_for_common_items_in_impls`, and `check_for_overlapping_inherent_impls` are the main helpers.
- `RegionId` indexes connected components in the large-impl-set algorithm.
- Large impl sets use `ConnectedRegion { idents, impl_blocks }` plus reverse maps from item symbols to region ids.

## Control Flow

The query scans free HIR items and only processes ADT and trait definitions that can own inherent impls. For each definition, it fetches `tcx.inherent_impls`, computes the active `OverlapMode`, and pairs each impl with its associated items.

For fewer than 500 impls, the checker runs a direct pairwise loop. It first detects duplicate normalized identifiers within each impl, then compares later impls only if their associated item names and namespaces collide hygienically. Potentially colliding impl pairs are passed to `traits::overlapping_inherent_impls`; if the types can overlap, every common associated item emits E0592 with ambiguity or placeholder notes from the overlap result.

For large impl sets, it builds connected regions by shared item symbols, merges regions as needed, and then runs the same duplicate and pairwise overlap checks within each connected component. This avoids comparing impls that cannot collide by item name.

## Dependencies

The file depends on associated item metadata, HIR free-item iteration, definition kinds, specialization overlap mode, trait-selection overlap checking, hygienic identifier normalization, index vectors, `FxIndexMap/FxIndexSet`, `SmallVec`, and diagnostics.

## Integration Points

`coherence/mod.rs` registers `crate_inherent_impls_overlap_check`. The query depends on `tcx.inherent_impls`, which comes from `inherent_impls.rs`, and on trait selection's inherent-overlap solver. Analysis forces this query after inherent impl collection so duplicate method/const/type names are reported before later method lookup relies on a unique item.

## Risks

The most important risk is missing a collision due to hygiene, namespace, or connected-component grouping mistakes. The large-set algorithm intentionally uses unhygienic symbols for grouping and then rechecks hygienic equality before diagnostics; changing either side can produce false negatives or quadratic work. Skipping the leak check for inherent impls is intentional, so solver behavior and placeholder notes must remain aligned with accepted coherence rules.

## Test/Build Signals

Build signals include successful compilation of overlap query providers and index-vector component logic. Test signals should cover duplicate names inside one impl, two overlapping impls with the same method/const/type name, same symbol in different namespaces, macro hygiene distinctions, non-overlapping impls with common item names, placeholder or intercrate ambiguity notes, and stress cases above the 500-impl threshold.
