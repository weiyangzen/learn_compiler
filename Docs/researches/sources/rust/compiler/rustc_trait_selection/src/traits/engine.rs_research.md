# Research: sources/rust/compiler/rustc_trait_selection/src/traits/engine.rs

## Purpose

This file provides the ergonomic obligation engine wrapper used outside HIR/MIR type checking. It selects the old or next trait solver engine, offers a convenient `ObligationCtxt`, and exposes common operations that register generated obligations into the active engine.

## Important APIs/data structures

- `TraitEngineExt::new` chooses `NextFulfillmentCtxt` when `infcx.next_trait_solver()` is true, otherwise `FulfillmentContext`.
- `ObligationCtxt<'a, 'tcx, E>` holds an `InferCtxt` and a `RefCell<Box<dyn TraitEngine>>`.
- `ObligationCtxt::new` creates a scrubbed-error context; `new_with_diagnostics` preserves full `FulfillmentError` diagnostics.
- Registration helpers include `register_obligation`, `register_obligations`, `register_infer_ok_obligations`, and `register_bound`.
- Relation helpers include `normalize`, `eq`, `eq_trace`, `sub`, `sup`, `relate`, and `lub`.
- Evaluation helpers include `try_evaluate_obligations`, `evaluate_obligations_error_on_ambiguity`, `into_pending_obligations`, and region-resolution methods.
- Normalization helpers wrap deep and structural normalization through the selected engine.

## Control flow

Consumers create an `ObligationCtxt` with an inference context. Operations such as equality, subtyping, or normalization are delegated to `InferCtxt::at(...)` and any resulting obligations are registered with the boxed engine. Evaluation then asks the engine to either try resolving pending obligations while leaving ambiguity pending, or to treat ambiguity as an error. Region resolution consumes the context to avoid ignoring later region constraints.

`assumed_wf_types` fetches assumed well-formed input types for a body, deeply normalizes each type through the active engine, accumulates normalized types into an `FxIndexSet`, and returns solver errors if normalization fails. Query-response construction delegates pending obligations to `InferCtxt::make_canonicalized_query_response`.

## Dependencies

The file depends on the `TraitEngine` trait from `rustc_infer`, old fulfillment from `fulfill.rs`, next fulfillment from `crate::solve`, normalization and structural-normalization extensions, region resolution helpers, canonical query response machinery, and standard type relation APIs from `rustc_infer`.

## Integration points

Many sibling modules use `ObligationCtxt` for local proof attempts: coherence, const evaluatability, dyn receiver dispatch indirectly through predicate checks, misc field validation, normalization, and impossible-predicate checks. `mod.rs` re-exports `ObligationCtxt` and `TraitEngineExt`, making this file the main facade over old and next solver engines.

## Risks

The wrapper must not mix old and next solver modes incorrectly; `TraitEngineExt::new` asserts against old-solver use when the next solver is globally enabled. The internal `RefCell` permits flexible registration while iterating but can hide ordering mistakes. Region resolution consumes the context by design; using trait-solving operations afterward would miss constraints. Deep normalization asserts that the old-solver fulfillment context starts without pending obligations, so callers must respect that contract.

## Test/build signals

Signals include tests for obligation registration/evaluation, canonical queries, assumed well-formed types, old/new solver switching, structural normalization, and region error reporting. Compiler bootstrap also exercises the assertion paths around global next-solver configuration.
