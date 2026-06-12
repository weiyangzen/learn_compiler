# Research: sources/rust/compiler/rustc_trait_selection/src/solve/fulfill.rs

## Purpose
This file implements the next-solver fulfillment engine. It stores pending predicate obligations, repeatedly evaluates them through `SolverDelegate`, tracks stalled and overflowed obligations, and converts solver outcomes into fulfillment errors.

## Important APIs and Data Structures
- `FulfillmentCtxt<'tcx, E>` implements `TraitEngine<'tcx, E>` for next-solver inference contexts.
- `ObligationStorage` stores `pending` obligations with optional `GoalStalledOn` metadata and `overflowed` obligations detected during fulfillment.
- `NextSolverError` distinguishes true errors, ambiguity, and overflow before converting into diagnostic-facing error types.
- `FromSolverError` impls convert `NextSolverError` into either `FulfillmentError` or `ScrubbedTraitError`.

## Control Flow
`register_predicate_obligation` appends an obligation and asserts the context is used in the same inference snapshot in which it was created. `try_evaluate_obligations` drains pending obligations in a loop, checks recursion limits, runs delegate fast paths when enabled, then evaluates root goals. True `NoSolution` results become errors. Successful evaluations update the obligation predicate with the resolved goal, increment recursion depth on inference progress, and either finish, requeue as stalled/ambiguous, or record HIR region-dependent goals. The loop stops when no obligation made progress. Overflow handling probes another evaluation step and moves changing obligations into the overflow list. `collect_remaining_errors` drains ambiguities and overflows at the end.

## Dependencies
The module depends on `rustc_infer::traits` fulfillment traits and obligation types, `rustc_next_trait_solver::solve` evaluation results, `TyCtxt` typing modes, `SolverDelegate`, and local error derivation helpers in `derive_errors`.

## Integration Points
`solve::normalize` uses this context to discharge alias-normalization obligations. Trait checking uses it as the next-solver implementation of the generic `TraitEngine`. Diagnostic conversion calls into `solve/fulfill/derive_errors.rs` to produce better leaf obligations and error codes. Coroutine analysis can drain stalled coroutine obligations during analysis typing mode.

## Risks
Snapshot checking is essential: using a fulfillment context across rolled-back inference state can cause subtle bugs. Fast paths must match full solver behavior closely enough not to lose obligations. Overflow detection intentionally probes and avoids eagerly returning errors, which can obscure exact recursion sources. The region-dependent HIR goal recording is conservative but still has FIXME coverage gaps for inference variables hidden inside opaque storage.

## Test and Build Signals
Next-solver fulfillment tests should show stable ambiguity/error behavior. Recursion-limit and overflow UI tests validate overflow classification. HIR typeck and MIR borrowck tests involving region-dependent trait goals are important for ICE prevention.
