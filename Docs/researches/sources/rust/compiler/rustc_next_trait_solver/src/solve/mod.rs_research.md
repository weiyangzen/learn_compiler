# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/mod.rs

## Purpose

This file is the top-level module for the next-generation trait solver. It declares solver submodules, re-exports key solver APIs, defines global helper functions and constants, implements several base predicate computations, and provides candidate merge and ambiguity handling shared by the rest of the solver.

## Important APIs and Data Structures

- Module declarations include alias relation, assembly, effect goals, eval context, inspect, normalizes-to, projection goals, search graph, and trait goals.
- Re-exports include `rustc_type_ir::solve::*` and selected eval-context APIs such as `EvalCtxt`, `GenerateProofTree`, and root proof-tree provider helpers.
- `FIXPOINT_STEP_LIMIT` is the fixed limit for nested-goal fixpoint iterations.
- `HasChanged`, `GoalEvaluation`, and `GoalStalledOn` represent evaluation results and stalled-goal fast-path state.
- `MergeCandidateInfo`, `try_merge_candidates`, `bail_with_ambiguity`, and `flounder` manage multiple candidate responses.

## Control Flow

The file implements direct computation for predicate forms that do not need a full candidate assembly path: type and region outlives, coercion, subtyping, dyn compatibility, well-formedness, unstable feature availability, const evaluatability, and const-argument type checking. These routines usually register constraints or add nested goals, then call `evaluate_added_goals_and_make_canonical_response`.

Candidate merging first prefers any always-applicable candidate whose response is certain and has no inference or external constraints. If none exists, it accepts equal responses across all candidates. Otherwise it flounders: no candidates means `NoSolution`, while multiple incompatible candidates produce an ambiguous no-constraints response whose `MaybeInfo` combines candidate ambiguity causes.

Structural normalization helpers emit alias-relation goals for aliases before matching on types or consts. Opaque rigidity is determined by typing mode and whether the opaque can be defined by the current body.

## Dependencies

This module depends on `rustc_type_ir` predicate, canonical response, and typing-mode types. It depends on the eval context for actual solving and on assembly candidate data. It is the parent module for the sibling solver components in the listed file group.

## Integration Points

- Every listed solver submodule is declared from here.
- `EvalCtxt::compute_goal` in `eval_ctxt/mod.rs` calls the base predicate methods defined here.
- Candidate assembly paths use `try_merge_candidates` and `flounder` to produce final responses.
- `search_graph.rs` imports `FIXPOINT_STEP_LIMIT` and helper response-shape checks.

## Risks

The fixed iteration limit trades predictable behavior for possible overflow ambiguity in deeply recursive cases. The merge heuristic is intentionally conservative; returning ambiguity instead of selecting a candidate affects inference and diagnostics. Helpers such as `has_no_inference_or_external_constraints` and `has_only_region_constraints` define response-shape shortcuts used by cycle and changed-state logic, so mistakes there could affect cache reuse or cycle classification.

## Test and Build Signals

The file references const-evaluation behavior, generic const expression limitations, and normalization needs before structural matching. Useful tests include subtyping of inference variables, const evaluatability ambiguity, dyn compatibility failure, well-formedness expansion, candidate merge equality, and ambiguous multi-candidate floundering. Build signals include successful integration of every declared submodule and shared type re-export.
