# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/type_op/implied_outlives_bounds.rs

## Purpose

`implied_outlives_bounds.rs` computes region and type/alias outlives bounds implied by the well-formedness of a type. Borrowck uses these implied bounds to seed region reasoning for function signatures, impl headers, and other well-formed input types.

## Important APIs/Data Structures

- `ImpliedOutlivesBounds<'tcx>` is implemented as a `QueryTypeOp` with `QueryResponse = Vec<OutlivesBound<'tcx>>`.
- `compute_implied_outlives_bounds_inner` performs the actual local computation.
- `OutlivesBound<'tcx>` variants produced include region-sub-region, region-sub-param, and region-sub-alias relationships.
- `ContainsBevyParamSet` is a compatibility visitor for a specific `bevy_ecs::ParamSet` implied-bounds workaround.
- `implied_bounds_from_components` converts `ty::outlives::Component` values into `OutlivesBound` entries.

## Control Flow

The fast path returns an empty vector for primitive types and the empty tuple. Otherwise, old-solver execution calls the tcx `implied_outlives_bounds` query, while next-solver local execution calls `compute_implied_outlives_bounds_inner`.

The local computation asserts that no region obligations are registered at entry, deeply normalizes the input type, and initializes a worklist with both the original and normalized type as well-formed terms. It repeatedly asks `wf::unnormalized_obligations` for obligations implied by each term's well-formedness, deeply normalizes each predicate, and filters for relevant outlives facts.

`WellFormed(term)` predicates are pushed back onto the worklist. `RegionOutlives('a: 'b)` is recorded as `RegionSubRegion('b, 'a)`. `TypeOutlives(T: 'r)` is decomposed by `push_outlives_components`, and each component is translated into more granular implied bounds.

The compatibility path detects `bevy_ecs::ParamSet` or references to it and, unless disabled, also derives implied bounds from registered region obligations.

## Dependencies

- Uses `ObligationCtxt::deeply_normalize` and `wf::unnormalized_obligations`.
- Uses rustc-infer `OutlivesBound` and `TypeOutlivesConstraint`.
- Uses `push_outlives_components` to decompose type-outlives predicates.
- Uses tcx query `implied_outlives_bounds` for old canonical query execution.
- Reads session option `-Zno-implied-bounds-compat`.

## Integration Points

- Implemented as a query type op through `type_op/mod.rs`, so it returns NLL region constraints alongside the vector result when used in borrowck.
- Borrowck callers are expected to normalize types before asking for implied bounds in several cases; the file still normalizes internally for safety and compatibility.
- WF obligation generation connects this operation to the broader well-formedness engine.
- The Bevy compatibility hook exists to preserve ecosystem behavior until the underlying implied-bounds issue is fully resolved.

## Risks

- Computing implied bounds from unnormalized types can be unsound; the comments warn that callers already normalize and the local function normalizes again.
- The worklist may encounter WF obligations not syntactically contained in the original type, so the visited set is required to avoid repeated processing.
- Bound variables are skipped via `no_bound_vars`; extending support for higher-ranked implied bounds would require more precise handling.
- The Bevy compatibility hack intentionally broadens implied bounds from registered obligations and must remain gated by options and detection.
- Placeholders, escaping aliases, and unresolved inference variables are conservatively ignored in component decomposition.

## Test/Build Signals

- Borrowck implied-bound tests involving `&'a T`, associated type normalization, and impl headers exercise this file.
- Regression tests for rust-lang issues referenced in comments, such as normalized signatures and unnormalized impl headers, are relevant signals.
- Ecosystem or targeted tests for `bevy_ecs::ParamSet` cover the compatibility path.
- Entry assertion failures indicate a caller started implied-bound computation with leaked region obligations.
