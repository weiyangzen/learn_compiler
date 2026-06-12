# Research: sources/rust/compiler/rustc_traits/src/implied_outlives_bounds.rs

## Purpose
This file provides the `implied_outlives_bounds` query, computing region outlives facts implied by a type under a parameter environment.

## Important APIs/Data Structures
The provider is `implied_outlives_bounds`, taking a `CanonicalImpliedOutlivesBoundsGoal` plus a `disable_implied_bounds_hack` flag and returning a canonical `QueryResponse<Vec<OutlivesBound>>`.

## Control Flow
The query enters canonical trait-query execution, destructures the `ParamEnvAnd<ImpliedOutlivesBounds>` key, and delegates to `compute_implied_outlives_bounds_inner` with `DUMMY_SP` and the hack flag.

## Dependencies
It depends on `rustc_infer` canonical response types, `OutlivesBound`, `TyCtxtInferExt`, and the implementation in `rustc_trait_selection::traits::query::type_op::implied_outlives_bounds`.

## Integration Points
The file is intentionally a provider layer; callers are directed to the type-op wrapper in `rustc_trait_selection`. Borrow checking and region inference use these implied bounds when deriving lifetime relationships from types.

## Risks
The boolean hack flag changes semantic behavior, so callers must pass it consistently. Because the provider is canonical, mismatched canonicalization can produce incomplete or non-reusable query results.

## Test/Build Signals
Signals include implied-bounds UI tests, higher-ranked lifetime tests, and successful canonical query response construction during `rustc_traits` compilation.
