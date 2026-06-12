# Research: sources/rust/compiler/rustc_trait_selection/src/solve/inspect/analyse.rs

## Purpose
This file provides the rustc-facing API for analyzing next-solver proof trees. It turns low-level canonical probe revisions into inspectable goals and candidates, supports nested-goal instantiation, and defines the visitor interface used by selection and diagnostics.

## Important APIs and Data Structures
- `InspectConfig` sets traversal limits, currently `max_depth`.
- `InspectGoal` wraps a goal, result, depth, source, original canonical values, final proof-tree revision, and optional `NormalizesTo` handling state.
- `InspectCandidate` represents one candidate/probe with kind, steps, final canonical state, result, and shallow certainty.
- `NormalizesToTermHack` hides the solver implementation detail where expected normalization terms are replaced with unconstrained inference variables.
- `ProofTreeVisitor` is the public visitor trait.
- `InferCtxtProofTreeExt` adds `visit_proof_tree` and `visit_proof_tree_at_depth` to `InferCtxt`.

## Control Flow
`InspectGoal::new` resolves the root proof-tree goal, combines root certainty with any extra `NormalizesTo` nested-goal certainty, and stores the final revision. `candidates_recur` walks probe steps, tracks added goals and impl args, skips probe kinds that are not true candidates, and creates `InspectCandidate` values when a canonical response was produced. Candidate methods instantiate nested goals or impl args by replaying canonical probe state into the current inference context. Nested `NormalizesTo` goals are evaluated in probes with a fresh unconstrained expected term, then constrained back to the original term so users see logical normalization behavior rather than the internal inference trick. Visitor entry points evaluate a proof tree through `SolverDelegate` and call `visit_goal`, respecting recursion depth.

## Dependencies
The module depends on `rustc_next_trait_solver` canonical instantiation, eager variable resolution, proof-tree inspect structures, `InferCtxt`, `TyCtxt`, obligation contexts, `GoalSource`, `Certainty`, and `NoSolution`.

## Integration Points
`solve/select.rs` uses `InspectGoal::candidates` and candidate instantiation to build old-style `Selection` results. `solve/fulfill/derive_errors.rs` uses the visitor interface to find the best leaf obligation for diagnostics. Query provider wiring in `solve.rs` supplies raw proof trees used here.

## Risks
Candidate instantiation mutates inference state unless explicitly wrapped in a probe, so callers must choose `visit_nested_no_probe`, `visit_nested_in_probe`, or manual probing carefully. The `NormalizesToTermHack` is intentionally compensating for a solver implementation detail and is a fragile area. The candidate-recursion code assumes certain probe steps are unreachable in specific contexts; proof-tree format changes can break those assumptions.

## Test and Build Signals
Selection and diagnostic UI tests are the main behavioral signal. Debug assertions and `bug!` paths catch unexpected probe shapes. Tests involving associated type normalization and nested obligations are particularly important because they exercise the term hack.
