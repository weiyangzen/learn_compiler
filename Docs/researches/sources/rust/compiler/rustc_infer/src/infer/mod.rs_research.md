# Research: sources/rust/compiler/rustc_infer/src/infer/mod.rs

## Purpose

This is the central inference-context module for `rustc_infer`. It defines the public `InferCtxt`, its mutable snapshotted inner state, common inference result/origin types, variable creation and resolution APIs, region constraint entry points, opaque-type storage accessors, and builder configuration.

## Important APIs/data structures

- `InferOk<T>` and `InferResult<T>` carry inferred values plus predicate obligations.
- `InferCtxtInner` stores undo logs, projection cache, type/const/int/float unification tables, region constraint storage, solver region constraints, region obligations, assumptions, and opaque type storage.
- `InferCtxt` wraps compiler context, typing mode, region behavior flags, caches, diagnostic state, universe tracking, and the mutable `InferCtxtInner`.
- `InferCtxtBuilder` configures `considering_regions`, HIR typeck mode, leak-check behavior, and next-solver usage.
- `SubregionOrigin`, `RegionVariableOrigin`, `NllRegionVariableOrigin`, `TypeTrace`, and `TypeOutlivesConstraint` provide diagnostic and provenance data for inference constraints.
- `TyOrConstInferVar` abstracts the small set of inference-variable kinds needed by hot fulfillment paths.

## Control flow

Clients create an inference context through the `TyCtxtInferExt::infer_ctxt` extension and `InferCtxtBuilder::build`, or through canonical/typing-environment builders. The context exposes constructors for type, const, numeric, and region variables, each recording origins and universe data. Subregion and equality constraints are pushed into `RegionConstraintStorage`. Registered type-outlives obligations are kept for later outlives processing.

Resolution APIs are split by depth. `shallow_resolve` and related functions opportunistically inspect current unification tables. `resolve_vars_if_possible` folds non-region variables where known. `fully_resolve` expects region inference to have completed and reports unresolved type/const/region variables through `FixupError` or delayed bugs. Universe APIs create and query universe indexes for higher-ranked reasoning. Drop logic acts as a guard for unconsumed opaque type storage in modes where it should have been drained.

## Dependencies

The module ties together all infer submodules listed in its `mod` declarations: `free_regions`, `freshen`, `lexical_region_resolve`, `opaque_types`, `outlives`, `projection`, `region_constraints`, `relate`, `resolve`, `snapshot`, `type_variable`, and `unify_key`. It depends heavily on `rustc_middle::ty`, `rustc_middle::traits`, undo logs, unification tables, diagnostics, HIR IDs/spans, and tracing.

## Integration points

This file is the API surface used by type checking, trait solving, borrow checking, and diagnostics. Outlives lowering uses `sub_regions`, `equate_regions`, `verify_generic_bound`, region obligation accessors, and `lexical_region_resolutions`. Opaque handling uses the storage accessors and typing-mode checks. Trait fulfillment uses inference-variable change detection and obligation inspection.

## Risks

Many methods assume they are not called during snapshots or after region constraints have been solved. Violating those phase boundaries can panic through assertions or missing storage. `typing_mode_raw` intentionally exposes erased trait-solver implementation details, so callers must choose the right mode-sensitive API. Universe state and placeholder assumptions are not fully snapshotted, as noted by comments, which is sensitive for new solver work. Opaque type storage has a drop guard, so forgetting to take or resolve entries surfaces as delayed bugs.

## Test/build signals

Build signals are broad: rustc typeck, trait solver, borrowck, canonical query, opaque type, and diagnostic suites. Local debug assertions and static size assertions catch invalid origins, bad snapshot usage, and unexpected region states during compiler test runs.
