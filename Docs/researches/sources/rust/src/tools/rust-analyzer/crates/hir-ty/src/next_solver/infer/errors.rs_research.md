# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/errors.rs

## Purpose
This file converts raw next-solver fulfillment failures into diagnostic-oriented `FulfillmentError`s. It classifies no-solution, ambiguity, and overflow cases and walks proof trees to find the most relevant leaf obligation.

## Important APIs and Data Structures
- `FulfillmentError` stores the selected failing obligation, error code, and root obligation.
- `FulfillmentErrorCode` distinguishes cycles, selection errors, projection mismatches, subtype errors, const equality errors, and ambiguity/overflow.
- `MismatchedProjectionTypes` wraps projection-related `TypeError`.
- `NextSolverError::into_fulfillment_error` is the conversion entry point.
- `BestObligation` is a `ProofTreeVisitor` that refines root obligations to useful nested obligations.
- `ChildMode` controls how nested obligations inherit or derive causes.

## Control Flow
True errors are passed to `fulfillment_error_for_no_solution`, which finds a best leaf obligation and maps predicate kinds to diagnostic codes. Stalled obligations are reevaluated in a probe to distinguish ordinary ambiguity from overflow; ordinary ambiguity may refine to a leaf obligation, while overflow usually avoids deep refinement. `find_best_leaf_obligation` resolves variables, visits the proof tree under inference fudge/probe behavior, and normalizes the selected obligation for diagnostics. `BestObligation` filters candidates, skips `do_not_recommend` impls, walks relevant nested goals, and manually detects common alias/projection failure causes.

## Dependencies
The file depends on solver proof-tree inspection, `GoalEvaluation`, `Certainty`, `MaybeCause`, local predicate kinds, clauses, aliases, type errors, selection errors, `SolverContext`, `InferCtxt`, and diagnostic normalization helpers.

## Integration Points
`fulfill.rs` produces `NextSolverError`, and this file turns those errors into the form expected by higher-level inference diagnostics. Proof-tree traversal links solver internals to obligation causes.

## Risks
Best-leaf selection is heuristic and uses probes/fudging because candidate traversal can otherwise guide inference. Some cause-derivation helpers currently return the original cause, so diagnostics may be less specific than rustc. Several paths panic if solver reevaluation produces an unexpected successful or no-solution result while collecting ambiguity errors.

## Test and Build Signals
Signals include trait-selection diagnostics, projection mismatch messages, const argument type failures, ambiguity and overflow reporting, `#[diagnostic::do_not_recommend]` behavior, higher-ranked projection failures, and alias well-formedness diagnostics.
