# Research: sources/rust/compiler/rustc_middle/src/ty/predicate.rs

## Purpose

This file defines the `rustc_middle::ty` predicate and clause facade types over the generic `rustc_type_ir` predicate model. It gives `TyCtxt`-specialized aliases for trait refs, alias terms, projection predicates, existential predicates, outlives predicates, subtype/coerce predicates, and related binder forms, then wraps interned predicate data in `Predicate<'tcx>` and `Clause<'tcx>` newtypes with cached type information.

The central distinction is that `Predicate<'tcx>` represents any solver-provable statement, including non-assumable predicates emitted by type checking, while `Clause<'tcx>` represents the subset of predicates that can appear as assumptions such as where-clause obligations. The file also provides trait-object existential predicate utilities and conversion/upcast paths into the interned predicate representation.

## Important APIs and Data Structures

- `Predicate<'tcx>` wraps `Interned<'tcx, WithCachedTypeInfo<Binder<'tcx, PredicateKind<'tcx>>>>`.
- `Clause<'tcx>` wraps the same interned representation but asserts that the bound predicate kind is `PredicateKind::Clause`.
- Type aliases such as `TraitRef`, `ProjectionPredicate`, `ExistentialPredicate`, `TraitPredicate`, `ClauseKind`, `PredicateKind`, and `Poly*` forms bind `rustc_type_ir` definitions to `TyCtxt<'tcx>`.
- `Predicate::kind`, `Clause::kind`, and `Clause::as_predicate` expose the bound logical payload while preserving binder context.
- `Predicate::flip_polarity` flips positive/negative trait predicates and returns `None` for non-trait predicates.
- `Predicate::allow_normalization` delegates to the `rustc_type_ir` inherent predicate API and documents the well-formedness normalization hazard.
- `Predicate::as_clause` and `Predicate::expect_clause` convert to `Clause`, with `expect_clause` ICEing if the predicate is not a clause.
- `Clause::as_trait_clause`, `as_projection_clause`, `as_type_outlives_clause`, and `as_region_outlives_clause` provide typed downcasts from `ClauseKind`.
- `ExistentialPredicateStableCmpExt::stable_cmp` provides incremental-stable ordering for dyn trait predicates.
- `ty::List<PolyExistentialPredicate>::principal`, `principal_def_id`, `projection_bounds`, `auto_traits`, and `without_auto_traits` expose the conventional layout of trait-object predicates.
- Many `UpcastFrom<TyCtxt<'tcx>, _>` impls route trait refs, trait predicates, outlives predicates, projections, host effects, normalizes-to predicates, and clauses into interned `Predicate` or `Clause` values.

## Control Flow

Simple accessors unwrap the interned binder and usually preserve binders by calling `rebind` after inspecting `skip_binder`. `Predicate::flip_polarity` maps over the bound predicate kind, only accepts `ClauseKind::Trait`, flips `PredicatePolarity`, transposes the optional result, then interns the new predicate through `tcx.mk_predicate`.

`Clause::instantiate_supertrait` is the most delicate control flow. It takes a poly trait ref and a supertrait clause, shifts bound variable indices from the supertrait by the number of bound variables on the input trait ref, instantiates early-bound self/trait args using the input trait ref args, concatenates the input and supertrait bound variable lists, then reuses or interns the final predicate as a clause. This avoids nested higher-ranked binders when deriving supertrait obligations from higher-ranked trait refs.

Existential trait-object helpers rely on the sorted/normalized predicate list convention: the principal trait, if any, is expected at index 0; projection bounds are filtered by variant; auto traits are filtered as `DefId`s. Stable comparison orders trait principal before projections and auto traits, and orders projections/auto traits by `def_path_hash` rather than unstable definition indices.

## Dependencies

The file depends heavily on `rustc_type_ir` for generic predicate, clause, trait-ref, alias, and relation model definitions. It uses `TyCtxt` for interning and for stable definition path hashes, `Interned` and `WithCachedTypeInfo` for compact cached storage, and `TypeFlags`/`DebruijnIndex` for type traversal metadata. Diagnostic conversion uses `rustc_errors::IntoDiagArg` and `ty::tls::with` to format lifted predicates and clauses through the current `TyCtxt`.

## Integration Points

These types are the middle-layer bridge between compiler-specific `TyCtxt` data and generic type-system code in `rustc_type_ir`. Trait solving, obligation generation, diagnostics, lowering of where clauses, dyn trait object handling, and type folding all consume these wrappers rather than raw `PredicateKind` where possible. The `UpcastFrom` impls are important ergonomic integration points because they let callers construct predicates and clauses from common domain objects without duplicating binder and interning boilerplate.

`Clause::instantiate_supertrait` integrates directly with supertrait elaboration and must match the binder semantics expected by higher-ranked trait bounds. The existential-list methods are used by dyn object construction, printing, relation, and vtable-related logic that needs to distinguish principal trait, associated type projections, and auto traits.

## Risks

The largest correctness risk is binder accounting. Incorrect shifting or concatenation in `instantiate_supertrait` can produce obligations with the wrong De Bruijn levels, especially for nested higher-ranked supertraits. Another risk is assuming `Clause(self.0)` is valid without checking; this file centralizes that in `expect_clause`, but callers that misuse it will ICE. The trait-object helpers assume a canonical predicate list ordering; if construction elsewhere changes without updating these helpers, `principal()` can return the wrong result. Stable ordering must remain independent of crate-local definition index ordering to preserve incremental behavior.

## Test and Build Signals

The file has 64-bit static size assertions for `PredicateKind` and `WithCachedTypeInfo<PredicateKind>`, so layout regressions are caught at compile time. Behavioral coverage is expected through rustc type-system tests involving where clauses, trait solving, dyn trait objects, supertrait elaboration, negative trait predicates, projection normalization, and diagnostics that format predicates or clauses. Incremental compilation tests can signal regressions in `stable_cmp`.
