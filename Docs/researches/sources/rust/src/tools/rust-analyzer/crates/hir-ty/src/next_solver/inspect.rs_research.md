# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/inspect.rs

## Purpose

This file exposes a visitor-oriented view of next-solver proof trees. It wraps raw `rustc_next_trait_solver` inspection data into `InspectGoal` and `InspectCandidate`, supports nested-goal instantiation, and gives clients a bounded `ProofTreeVisitor` API.

## Important APIs and Data Structures

- `InspectConfig` currently stores proof-tree maximum recursion depth.
- `InspectGoal<'a, 'db>` stores the inference context, depth, original canonical values, eager-resolved goal, result, final proof-tree revision, optional `NormalizesTo` hack data, and source.
- `InspectCandidate<'a, 'db>` stores a candidate's probe kind, accumulated probe steps, final canonical state, full result, and shallow certainty.
- `NormalizesToTermHack<'db>` constrains the real expected term against the solver-created unconstrained term for `NormalizesTo` goals.
- `ProofTreeVisitor<'db>` is the public traversal trait.
- `InferCtxt::visit_proof_tree` and `visit_proof_tree_at_depth` are entry points.

## Control Flow

`visit_proof_tree` evaluates a root goal for a proof tree and wraps it in `InspectGoal::new`. `InspectGoal::candidates` recursively walks probe steps, accumulating added goals and impl-arg records until probes with final responses become `InspectCandidate`s. Candidate instantiation replays canonical state into the current inference context, optionally applies the `NormalizesToTermHack`, and builds nested `InspectGoal`s for added goals.

For `NormalizesTo` nested goals, the expected term is replaced by a fresh unconstrained term before evaluation. The hack later equates the original and unconstrained terms and evaluates nested obligations to present a result that appears as if the expected term was not hidden.

## Dependencies

The file depends on `rustc_next_trait_solver` canonical instantiation, eager variable resolution, proof-tree evaluation, and solver inspection types. It uses local `InferCtxt`, `SolverContext`, `Goal`, `Predicate`, `NormalizesTo`, `ObligationCtxt`, `NextSolverError`, and obligation types.

## Integration Points

`select.rs` consumes `InspectGoal::candidates`, `InspectCandidate::instantiate_nested_goals`, and `instantiate_impl_args` to implement trait selection. Diagnostics or tooling can implement `ProofTreeVisitor` to inspect solver behavior. The code uses `probe` to avoid leaking constraints while exploring alternative candidates.

## Risks

Candidate instantiation intentionally mutates the inference context unless callers choose probe-based traversal. The `NormalizesToTermHack` is acknowledged as a workaround and can be fragile around nested goals and ambiguity. The candidate walker panics for probe kinds that should not assemble candidates. Recursion is bounded by `InspectConfig::max_depth`, so deep proof trees can be truncated.

## Test and Build Signals

Signals include proof-tree traversal for root and nested goals, correct candidate extraction from trait/root/opaque/rigid-alias probes, impl-arg instantiation for impl candidates, no constraint leakage across probed alternatives, and accurate handling of `NormalizesTo` candidate certainty.
