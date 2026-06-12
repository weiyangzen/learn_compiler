# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/dropck_outlives.rs

## Purpose

`dropck_outlives.rs` computes the types, regions, aliases, and overflow cases that must be considered live when a value of a given type is dropped. This supports drop-checking in borrowck by approximating what data may be observed by destructors.

## Important APIs/Data Structures

- `trivial_dropck_outlives(tcx, ty)` quickly classifies types that do not impose dropck outlives requirements.
- `compute_dropck_outlives_inner(ocx, goal, span)` is the `NoSolution`-based wrapper used by query type ops.
- `compute_dropck_outlives_with_errors(ocx, goal, span)` performs the full stack walk and preserves typed solver errors.
- `dtorck_constraint_for_ty_inner(tcx, typing_env, span, depth, ty, constraints)` expands one type into `DropckConstraint` components.
- `DropckOutlives<'tcx>` is the query/type-op key containing `dropped_ty`.
- `DropckOutlivesResult<'tcx>` contains collected `kinds` and recursion `overflows`.
- `DropckConstraint<'tcx>` provides intermediate `dtorck_types`, `outlives`, and `overflows` lists.

## Control Flow

The computation starts with `dropped_ty` on `ty_stack` and an empty visited set. For each type, `dtorck_constraint_for_ty_inner` expands it into immediate destructor-relevant constraints. Collected `outlives` entries are appended to the result, while `dtorck_types` are normalized and pushed back onto the stack for deeper expansion.

Normalization of each discovered dtorck type uses `At::query_normalize`. If that fails, the code flushes pending obligations and reruns deep normalization to obtain reportable errors for borrowck. Type parameters are ignored because they live for the function duration, unresolved aliases are conservatively recorded in the result, and other fresh types are recursively processed once.

`dtorck_constraint_for_ty_inner` short-circuits trivial types, recurses into arrays, slices, patterns, tuples, closures, and coroutine closures, and handles ADTs by instantiating the `adt_dtorck_constraint` query result with the ADT args. Dynamic types are required to outlive directly. Aliases, parameters, and unsafe binders are fed into the dtorck stack for later normalization or conservative handling.

Coroutine handling is more specialized: if MIR coroutine witnesses contain any field needing drop under an erased typing environment, all upvars and the resume type are treated as use-live. Otherwise, only upvars are recursively considered for ordinary drop-liveness.

## Dependencies

- Uses `DropckOutlives` from type-op query keys and `DropckConstraint`/`DropckOutlivesResult` from `rustc_middle::traits::query`.
- Uses `QueryNormalizeExt` to normalize discovered dtorck types through canonical normalization.
- Uses `ObligationCtxt` to register normalization obligations and evaluate pending obligations on error paths.
- Uses `FromSolverError` and `NextSolverError` to keep the generic error-returning variant usable with next-solver errors.
- Uses `tcx.at(span).adt_dtorck_constraint` for ADT-specific destructor constraints.

## Integration Points

- `traits/query/type_op/outlives.rs` exposes this computation as the `DropckOutlives` `QueryTypeOp`.
- Borrowck consumes `DropckOutlivesResult` as region constraints for NLL drop-liveness.
- ADT constraints integrate with type-level dropck metadata computed elsewhere in rustc.
- Coroutine witness inspection ties this query to MIR coroutine layout information.
- Query normalization can create obligations that are registered on the same `ObligationCtxt`.

## Risks

- `trivial_dropck_outlives` is intentionally not equivalent to `needs_drop`; `PhantomData`-like ownership means using `needs_drop` as a replacement would be unsound.
- The coroutine path is approximate because witness regions are erased. It can require more upvars to be live than strictly necessary.
- Recursion-limit overflow short-circuits further processing to avoid expensive cascades, so diagnostics rely on the first recorded overflow being useful.
- Normalization failure handling is delicate: pending obligations must be flushed before deep normalization error recovery.
- Unresolved aliases are conservatively treated as potentially destructor-relevant; changing that may miss projection-dependent destructors.

## Test/Build Signals

- Dropck borrowck tests involving `PhantomData`, `ManuallyDrop`, dynamic types, recursive ADTs, arrays including empty arrays, and unresolved projections signal this file.
- Coroutine drop-liveness regressions are signaled by tests around locals stored across await points and captured references.
- Recursion-limit tests can exercise the `overflows` result path.
- Delayed bugs report unresolved placeholder, bound, inference, or error types reaching dropck unexpectedly.
