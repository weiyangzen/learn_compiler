# Research: sources/rust/compiler/rustc_hir_analysis/src/collect/item_bounds.rs

## Purpose

This file implements item-bound queries for associated types and opaque types. Item bounds are bounds attached to the item being defined, such as `type X: Trait` or `impl Trait` bounds, plus selected implied bounds from trait where clauses. It also provides optimized derived queries for all bounds, self bounds, non-self bounds, and impl supertrait outlives bounds.

## Important APIs and Data Structures

- `explicit_item_bounds(tcx, def_id)` returns all explicit item bounds.
- `explicit_item_self_bounds(tcx, def_id)` returns only self-type item bounds.
- `explicit_item_bounds_with_filter(tcx, def_id, filter)` is the shared implementation keyed by `PredicateFilter`.
- `item_bounds(tcx, def_id)` elaborates explicit item bounds into `ty::Clauses`.
- `item_self_bounds(tcx, def_id)` elaborates and filters self bounds.
- `item_non_self_bounds(tcx, def_id)` computes the set difference between all item bounds and self bounds.
- `impl_super_outlives(tcx, def_id)` extracts outlives clauses from elaborated impl trait supertraits.
- `associated_type_bounds` lowers associated type bounds and imports suitable `where Self::Assoc: ...` predicates from the parent trait.
- `opaque_type_bounds` lowers opaque type bounds without inheriting parent predicates.
- `remap_gat_vars_and_recurse_into_nested_projections` and `MapAndCompressBoundVars` remap higher-ranked GAT where-clause variables into identity generic parameters.
- `AssocTyToOpaque` folds RPITIT projection aliases back to opaque types for trait default method signature contexts.

## Control Flow

`explicit_item_bounds_with_filter` first handles RPITIT metadata. Trait-side RPITITs use the opaque HIR bounds but lower them as associated type projection bounds. Impl-side RPITIT item bounds are considered invalid and trigger `span_bug!`.

For ordinary HIR nodes, associated type items call `associated_type_bounds`. That function lowers written bounds against a projection type built with identity args, adds implicit `Sized` and default trait bounds for normal filters, and imports parent trait predicates that mention the associated type. Imported GAT predicates are remapped so the GAT's late-bound args become the GAT's own identity parameters, while remaining bound vars are compressed into a new binder.

Opaque types call `opaque_type_bounds`, which lowers only the opaque's own HIR bounds and adds implicit bounds for normal filters. Opaque types intentionally do not inherit parent bounds. Trait default method RPIT opaques need an extra fold through `AssocTyToOpaque` because lowering may temporarily represent RPITITs as associated type projections.

`item_bounds` and `item_self_bounds` elaborate the explicit bounds through `rustc_infer::traits::util::elaborate`. `item_non_self_bounds` uses `FxIndexSet` set difference to avoid recomputing non-self bounds downstream. `impl_super_outlives` elaborates the impl trait ref and keeps only `TypeOutlives` and `RegionOutlives` clauses.

## Dependencies

- `ItemCtxt` and `HirTyLowerer` for lowering HIR bounds into `ty::Clause` values.
- `PredicateFilter`, `ImpliedBoundsContext`, and `OverlappingAsssocItemConstraints` from `crate::hir_ty_lowering`.
- `rustc_middle::ty` for projection aliases, opaque types, binders, clauses, generic args, type folders, bound vars, and upcasting.
- `rustc_infer::traits::util::elaborate` for supertrait/bound elaboration.
- `assert_only_contains_predicates_from` from `predicates_of.rs` for debug-only filter invariants.

## Integration Points

- Query providers are installed by `collect.rs` for `item_bounds`, `explicit_item_bounds`, self/non-self variants, and `impl_super_outlives`.
- Trait predicate collection uses `trait_explicit_predicates_and_bounds`; this file imports associated-type-specific where clauses from that result.
- Predicate filtering must align with `predicates_of.rs`, which removes associated type bounds from trait predicates so they live under `explicit_item_bounds`.
- RPITIT handling depends on `tcx.opt_rpitit_info`, opaque HIR nodes, and `tcx.type_of` for projection-to-opaque conversion.

## Risks

- GAT remapping only works when GAT args are unique innermost late-bound vars. Clauses using duplicates, non-bound args, or higher-ranked associated type patterns are intentionally ignored; broadening support risks incorrect item bounds.
- The filter invariants are important. Downstream code assumes `SelfOnly`, `SelfTraitThatDefines`, and const filters contain only matching clause shapes.
- Importing parent trait where clauses for associated types can create cycles if predicate filtering diverges from `predicates_of.rs`.
- Trait default method RPITIT folding is subtle because associated type projections and opaque types are both involved.
- Set difference in `item_non_self_bounds` ignores spans and ordering by using clause sets; this is intended as an optimization but can hide ordering-sensitive assumptions if reused incorrectly.

## Test/Build Signals

- Associated type and GAT tests with `type X: Bound`, `where Self::X: Bound`, nested projections like `Self::A::B`, and higher-ranked GAT bounds signal `associated_type_bounds`.
- RPITIT and async-trait tests signal the RPITIT branches and `AssocTyToOpaque`.
- Tests involving `?Sized`, default traits, and const trait `[const]` bounds signal the filter-specific implicit-bound behavior.
- Trait solver cycles or debug assertion failures in implied/item bounds point to predicate filtering or imported parent predicates.
- UI tests around associated type bound checking in impls are strong regression signals because identity args are chosen to simplify impl comparison.
