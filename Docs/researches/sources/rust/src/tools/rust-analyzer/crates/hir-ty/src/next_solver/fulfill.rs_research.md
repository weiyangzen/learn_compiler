# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/fulfill.rs

## Purpose
This file implements the fulfillment loop for obligations evaluated by the next trait solver. It maintains pending obligations, repeatedly evaluates them, records stalled state, handles overflow, and turns unresolved obligations into next-solver error categories.

## Important APIs and Data Structures
- `FulfillmentCtxt` stores `ObligationStorage`, the snapshot depth it is valid in, and scratch storage for evaluation.
- `ObligationStorage` separates `pending` obligations from fulfillment-level `overflowed` obligations.
- `PendingObligations` pairs each `PredicateObligation` with optional `GoalStalledOn` data from the solver.
- `StalledOnCoroutines` is a proof-tree and type visitor used to drain obligations blocked on known coroutine definitions.
- `NextSolverError` categorizes true errors, ambiguities, and overflows.

## Control Flow
Obligations are registered into pending storage. `try_evaluate_obligations` drains pending obligations into scratch storage, checks recursion depth, tries solver fast paths, evaluates root goals, records proof-tree inspection data, and requeues maybe goals with their stalled state. If an evaluation changes inference state, the obligation's recursion depth increments and the loop runs again. If no obligation changed, evaluation stops. Overflow handling probes one more step to identify obligations that would change and moves them into `overflowed`.

## Dependencies
The file depends on `rustc_next_trait_solver` solver delegate APIs, `rustc_type_ir` certainty/visiting traits, local `SolverContext`, `InferCtxt`, `PredicateObligation`, `ProofTreeVisitor`, `TypingMode`, and next-solver type definitions.

## Integration Points
`ObligationCtxt` and inference APIs use this fulfillment context to process registered obligations. Diagnostics consume `NextSolverError` and later convert it through `infer/errors.rs`. Coroutine-specific draining integrates with analysis typing mode and proof-tree traversal.

## Risks
The snapshot-depth assertion is important: using one fulfillment context across rolled-back snapshots can corrupt obligations. Overflow classification is approximate and performed in a probe; mistakes can hide or repeat obligations. The coroutine stalled detector is explicitly not required to be complete, so missed cases become ambiguity diagnostics and false positives harm diagnostics.

## Test and Build Signals
Relevant signals include trait obligation tests involving ambiguity, overflow, inference progress across repeated root-goal evaluation, coroutine obligations in analysis mode, and diagnostics that distinguish true errors from ambiguous or overflowed obligations.
