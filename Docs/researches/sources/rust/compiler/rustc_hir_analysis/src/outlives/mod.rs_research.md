# Research: sources/rust/compiler/rustc_hir_analysis/src/outlives/mod.rs

## Purpose

This is the public coordinator for outlives inference inside `rustc_hir_analysis`. It exposes query provider functions for per-item inferred outlives predicates and for the crate-wide inferred predicate map.

## Important APIs and Data Structures

- `inferred_outlives_of(tcx, item_def_id) -> &[(ty::Clause, Span)]` returns inferred outlives clauses for eligible definitions.
- `inferred_outlives_crate(tcx, ()) -> CratePredicatesMap` computes and stores the crate-wide map.
- Submodules are `dump`, `explicit`, `implicit_infer`, and `utils`.

## Control Flow

`inferred_outlives_of` serves predicates for structs, enums, unions, and lazy type aliases from the crate map. It also has a generic-const-exprs special case for anon consts used as const parameter defaults: because their generics parent is adjusted elsewhere, it forwards to the parent item's inferred predicates. Other definitions return an empty slice.

`inferred_outlives_crate` calls `implicit_infer::infer_predicates`, then converts `RequiredPredicates` entries into arena-allocated `TypeOutlives` or `RegionOutlives` clauses. Const generic args are ignored because they impose no outlives constraints.

## Dependencies

It depends on `DefKind`, `CratePredicatesMap`, generic arg classification, `TyCtxt` allocation, `Upcast` to clauses, and the sibling implicit inference module.

## Integration Points

`lib.rs` registers both functions as query providers. The outputs feed param environments, WF checking, and internal dump diagnostics.

## Risks

Eligibility must stay aligned with the inference pass; serving predicates for unsupported def kinds would be misleading, while omitting lazy aliases or anon const defaults can drop required region constraints. The anon const forwarding relies on generics ownership behavior described in comments from `generics_of`.

## Test and Build Signals

Tests should cover inferred outlives for ADTs, lazy type aliases, const parameter defaults under `generic_const_exprs`, and absence of predicates for non-eligible items. Build signals include valid arena allocation lifetimes and stable query behavior.
