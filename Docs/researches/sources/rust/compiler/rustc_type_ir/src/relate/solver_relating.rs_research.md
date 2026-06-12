# Research: sources/rust/compiler/rustc_type_ir/src/relate/solver_relating.rs

## Purpose

This file implements the relation used by the next trait solver to equate or subtype type-IR values while collecting nested solver goals. It bridges `InferCtxtLike` mutation APIs, generic `Relate` traversal, and the predicate-emitting combine helpers.

## Important APIs/data structures

- `RelateExt` adds two convenience methods to inference contexts:
  - `relate` for variance-directed relation with aliases deferred by default.
  - `eq_structurally_relating_aliases` for invariant relation that structurally descends through aliases.
- `SolverRelating<'infcx, Infcx, I>` stores the inference context, alias strategy, parameter environment, span, ambient variance, emitted goals, and a `DelayedSet` cache keyed by `(variance, lhs_ty, rhs_ty)`.
- The `TypeRelation` implementation defines how types, regions, consts, binders, and generic args are related.
- The `PredicateEmittingRelation` implementation turns emitted predicates into `Goal`s and maps ambient variance to `AliasRelate` direction.

## Control flow

`RelateExt::relate` constructs `SolverRelating`, calls generic `relate`, and returns the collected goals. `relate_with_variance` composes the requested variance with the ambient variance, skips bivariant relation, and restores the old variance afterward.

`tys` shallow-resolves both sides, checks the per-relation cache, handles pairs of type inference variables according to ambient variance, instantiates one-sided type variables, or delegates to `super_combine_tys`. Covariant or contravariant unresolved variable pairs become `Subtype` goals; invariant pairs are equated directly.

`regions` translates ambient variance into `sub_regions` or `equate_regions` calls with `VisibleForLeakCheck::Yes`. `consts` delegates to `super_combine_consts`.

`binders` short-circuits equal or binder-free values. For covariant/contravariant relation, it enters a forall universe on the supertype side and instantiates the subtype side with inference variables. For invariant relation, it checks both directions to enforce a one-to-one correspondence between bound variables.

## Dependencies

The file depends on `InferCtxtLike`, `Relate`/`TypeRelation`, `combine_ty_args`, `super_combine_tys`, `super_combine_consts`, `Goal`, `VisibleForLeakCheck`, `DelayedSet`, and core type constructors and predicate kinds.

## Integration points

This is the next-solver-facing concrete relation. Its emitted goals are later evaluated by solver fulfillment. Region constraints are registered directly on the inference context. Alias handling integrates with solver normalization through `AliasRelate` goals unless structural alias relation is explicitly requested.

## Risks

The cache ignores inference-state mutations and emitted-goal multiplicity by design; this depends on later fulfillment loops making delayed constraints observable. Incorrect ambient variance composition changes subtype direction. Binder handling is subtle and relies on `enter_forall` plus inference instantiation to implement higher-ranked subtyping/equality. The `span` method currently returns a dummy span even though the struct stores a span, which may limit diagnostics or be intentional compatibility behavior.

## Test/build signals

Relevant signals are next-solver tests for subtyping, HRTB binder equality/subtyping, alias relation goal emission, region leak checking, and inference-variable instantiation. Diagnostics tests may reveal changes in span handling. Regression tests should cover repeated relation calls that hit the local cache.
