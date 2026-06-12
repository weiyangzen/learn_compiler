# Research: sources/rust/compiler/rustc_trait_selection/src/traits/fulfill.rs

## Purpose

This file implements the old trait solver fulfillment engine. It manages pending predicate obligations, repeatedly attempts selection/normalization/proof, records stalled obligations, detects cycles, and converts old-solver forest errors into public fulfillment error types.

## Important APIs/data structures

- `FulfillmentContext<'tcx, E>` stores an `ObligationForest<PendingPredicateObligation<'tcx>>`, the snapshot in which it is usable, and error type marker.
- `PendingPredicateObligation<'tcx>` wraps a `PredicateObligation` plus a `stalled_on` list of type/const inference variables.
- `FulfillProcessor` implements `ObligationProcessor` and contains the core per-predicate state machine.
- `mk_pending` converts nested obligations into pending forest obligations and increments recursion depth.
- Predicate-specific processors handle trait obligations, projection obligations, host-effect obligations, const evaluatability, const equality, subtype/coerce predicates, well-formedness, dyn compatibility, and unstable feature gates.
- `OldSolverError` adapts `ObligationForest` errors into either full `FulfillmentError` or scrubbed `ScrubbedTraitError`.

## Control flow

New obligations are registered after resolving predicate variables and checking that the parameter environment has no non-region inference. `try_evaluate_obligations` creates a `SelectionContext` and processes the forest. The forest asks `needs_process_obligation` whether an item should run; this uses `stalled_on` fast paths so unchanged inference variables skip expensive work. `process_obligation` clears stall state, resolves the predicate, applies a sizedness fast path, normalizes aliases, handles higher-ranked binders by leaking placeholders when appropriate, and then dispatches by predicate kind.

Trait predicates use `poly_select`; success enqueues nested obligations, ambiguity stalls on unresolved trait-ref args, and errors become selection failures. Projection predicates use `poly_project_and_unify_term`; failed normalization stalls, recursive results requeue the projection, and mismatches become projection errors. Region outlives predicates register region constraints when regions are being considered. Well-formedness asks `wf::obligations`, subtype/coerce predicates call inference helpers, dyn compatibility consults `tcx.is_dyn_compatible`, const evaluatability calls `const_evaluatable::is_const_evaluatable`, and host-effect predicates delegate to `effects.rs`.

Const equality first tries abstract/equality-based handling, then evaluates unevaluated constants when possible and either proves equality, stalls on generics/infers, or reports mismatch/evaluation errors. Backedges are accepted only for coinductive cycles; other cycles become fulfillment errors. There is also a coroutine-specific drain path that removes obligations stalled on selected coroutine definitions during analysis.

## Dependencies

The file depends on `rustc_data_structures::obligation_forest`, old selection, projection normalization, host-effect evaluation, const evaluatability, well-formedness, inference relation helpers, region handling, and error reporting. It imports `TraitEngine` and implements it for the old solver.

## Integration points

`engine.rs` chooses `FulfillmentContext` when the next trait solver is not active. Most type checking code interacts with it through `ObligationCtxt` or directly via the `TraitEngine` trait. `mod.rs` re-exports `FulfillmentContext`, `PendingPredicateObligation`, and `OldSolverError`. Coherence and other modules use the error conversions to distinguish true errors, ambiguity, and cycles.

## Risks

This is performance-critical; comments identify hot paths in `needs_process_obligation` and `skippable_obligations`. Incorrect stall tracking can cause missed progress or repeated expensive work. Predicate dispatch must preserve old-solver semantics while coexisting with next-solver-only predicate kinds. Overflow, ambiguity, and cycle classification directly affect diagnostics and soundness. Snapshot misuse is guarded by assertions but remains a subtle integration constraint.

## Test/build signals

Important signals include trait selection UI tests, projection normalization tests, associated type mismatch tests, const generics and `ConstEquate`, dyn compatibility predicates, const trait effects, region outlives constraints, coinductive auto-trait cycles, coroutine analysis, and compile-time perf suites sensitive to trait solving.
