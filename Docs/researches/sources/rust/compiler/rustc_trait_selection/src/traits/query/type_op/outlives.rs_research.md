# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/type_op/outlives.rs

## Purpose

`outlives.rs` adapts dropck-outlives computation into the generic `QueryTypeOp` framework. It provides the type-op implementation for `DropckOutlives<'tcx>`.

## Important APIs/Data Structures

- `DropckOutlives<'tcx>` query/type-op key is imported from the type-op query definitions.
- `QueryResponse = DropckOutlivesResult<'tcx>`.
- `try_fast_path` uses `trivial_dropck_outlives` and returns `DropckOutlivesResult::default` when no dropck outlives constraints are possible.
- `perform_query` calls `tcx.dropck_outlives`.
- `perform_locally_with_next_solver` calls `compute_dropck_outlives_inner`.

## Control Flow

The implementation first attempts to avoid query execution for trivially dropck-clean types. If the fast path does not apply, old-solver execution canonicalizes and calls the tcx `dropck_outlives` query through the framework. Next-solver execution computes the result locally inside the caller's `ObligationCtxt`.

## Dependencies

- Depends on `dropck_outlives::{compute_dropck_outlives_inner, trivial_dropck_outlives}` for actual semantics.
- Depends on `type_op/mod.rs` for canonicalization, local next-solver execution, and region constraint scraping.
- Uses rustc-middle `DropckOutlivesResult` and `NoSolution`.

## Integration Points

- Bridges borrowck's generic type-op calls to the dropck-specific implementation in `query/dropck_outlives.rs`.
- Old query provider is the tcx `dropck_outlives` query.
- New solver mode avoids canonical tcx query execution and reuses the local computation.

## Risks

- The fast path must agree with `compute_dropck_outlives_inner`; returning an empty result for a nontrivial type would skip required drop-liveness constraints.
- Any future change to `DropckOutlivesResult::default` semantics would affect the fast path.

## Test/Build Signals

- Dropck/NLL borrowck tests signal both the fast path and full computation.
- Build failures around `DropckOutlives` query signatures identify API drift between rustc-middle and this adapter.
