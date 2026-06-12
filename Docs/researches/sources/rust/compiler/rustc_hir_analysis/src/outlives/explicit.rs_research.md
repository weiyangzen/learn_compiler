# Research: sources/rust/compiler/rustc_hir_analysis/src/outlives/explicit.rs

## Purpose

This module builds a cached map of explicit outlives predicates declared on items. It converts explicit `T: 'a` and `'a: 'b` clauses into the `RequiredPredicates` representation used by implicit outlives inference.

## Important APIs and Data Structures

- `ExplicitPredicatesMap<'tcx>` wraps `FxIndexMap<DefId, EarlyBinder<RequiredPredicates>>`.
- `ExplicitPredicatesMap::new()` creates an empty cache.
- `explicit_predicates_of(tcx, def_id)` retrieves or computes the required outlives predicates for a definition.

## Control Flow

On cache miss, the module chooses `tcx.explicit_predicates_of` for local definitions and `tcx.predicates_of` for remote definitions. It scans all predicates, keeps only `TypeOutlives` and `RegionOutlives`, inserts each via `utils::insert_outlives_predicate`, ignores trait/projection/const/WF/effect predicates, and binds the result in an `EarlyBinder`.

## Dependencies

It depends on `rustc_middle::ty` predicate APIs, `OutlivesPredicate`, `FxIndexMap`, and `outlives::utils::{RequiredPredicates, insert_outlives_predicate}`.

## Integration Points

`implicit_infer.rs` owns an `ExplicitPredicatesMap` while computing fixed-point inferred outlives. It uses this map when field types mention ADTs, lazy type aliases, trait objects, or projections whose definitions include explicit outlives requirements.

## Risks

Local and remote predicate sources differ intentionally; changing that could duplicate or miss predicates. The conversion decomposes type outlives predicates through `insert_outlives_predicate`, so aliases and bound regions follow utility-module semantics. New clause kinds are ignored unless they need outlives propagation.

## Test and Build Signals

Tests should cover structs or aliases whose field types reference definitions with explicit `where T: 'a` or `'a: 'b` clauses, including remote definitions. Build signals are stable inferred outlives query results and no missing predicates in dump diagnostics.
