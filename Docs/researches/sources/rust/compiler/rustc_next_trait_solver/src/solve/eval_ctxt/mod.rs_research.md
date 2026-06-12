# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/eval_ctxt/mod.rs

## Purpose

This file defines the evaluation context for the next trait solver. It is the central execution engine for canonical goal evaluation: it enters roots and canonical queries, dispatches predicate kinds, manages nested goals, applies query responses, handles erased-opaque retries, performs leak or placeholder handling, builds canonical responses, and records proof-tree events.

## Important APIs and Data Structures

- `EvalCtxt<'a, D, I>` holds the solver delegate, search graph, canonical var values, current goal kind, nested goals, input universe boundary, opaque storage baseline, origin span, taint state, opaque-access rerun state, and inspect builder.
- `CurrentGoalKind` classifies root queries as miscellaneous, coinductive trait, or `NormalizesTo`; this affects cycle productivity and response behavior.
- `SolverDelegateEvalExt` exposes root-facing methods: `evaluate_root_goal`, `root_goal_may_hold_opaque_types_jank`, `root_goal_may_hold_with_depth`, and proof-tree evaluation.
- `GoalEvaluation`, `GoalStalledOn`, `HasChanged`, `RerunDecision`, and `GenerateProofTree` carry evaluation results and fast-path state.
- `ReplaceAliasWithInfer` eagerly replaces aliases in added goals with inference variables plus `AliasRelate` goals.

## Control Flow

Root callers use `EvalCtxt::enter_root`, which creates a fresh `SearchGraph` and an outer context. Nested canonical queries use `enter_canonical`, which builds a delegate from canonical input, registers predefined opaques, initializes canonical variable state, invokes goal computation, finalizes inspect state, resets opaque storage, and returns both the query result and opaque-access information.

`evaluate_goal_raw` is the main recursive driver. It optionally reuses stalled results, resolves current inference state, tries an erased-not-coherence canonicalization when permitted, decides whether to rerun in the original typing mode, then sends the canonical goal into the search graph. Successful responses are instantiated and applied back into the current context. Ambiguous unchanged goals record `GoalStalledOn` so later reevaluation can be skipped until relevant vars, sub-roots, or opaque storage entries change.

`compute_goal` dispatches each `PredicateKind` to specialized routines in this file or sibling modules. Added goals are processed by `try_evaluate_added_goals` with a fixed iteration cap. Normalizes-to nested goals receive special handling: the expected RHS is replaced with a fresh inference term before evaluation, then equated structurally afterward so the RHS does not bias candidate selection.

Response construction evaluates nested goals, performs leak checking or next-generation placeholder handling, optionally uplifts ambiguous normalization goals to the caller, computes external region and opaque constraints, resolves variables, deduplicates old region constraints, and canonicalizes the final `Response`.

## Dependencies

The file depends on canonicalization helpers, the search graph, delegate methods, coherence checks, placeholder replacement, eager variable resolution, normalizes-to handling, projection handling, effect goals, and inspect builders. It re-declares carefully selected inference operations through `EvalCtxt` rather than exposing the underlying inference context directly.

## Integration Points

- Publicly re-exported from `solve/mod.rs` as the primary solver execution API.
- Implements the root methods used by compiler contexts through `SolverDelegateEvalExt`.
- Called by `search_graph.rs` to compute canonical goals during cycle-aware evaluation.
- Supplies nested-goal sources used by `step_kind_for_source`, which feeds coinductive, inductive, or unknown cycle classification.
- Integrates with `inspect/build.rs` through `add_goal`, `record_impl_args`, `make_canonical_response`, and probe final-state calls.

## Risks

The strongest risks are semantic rather than mechanical. Cycle productivity depends on `GoalSource` classification, so new nested-goal sources or changed classifications can affect soundness. Erased-opaque retry decisions are complex and typing-mode-specific. `tainted` protects against making responses after a failed nested-goal evaluation, but callers must respect the probe boundaries. Normalization goal RHS replacement is subtle; failing to keep it unconstrained can cause incorrect candidate selection or ICEs. The fixed `FIXPOINT_STEP_LIMIT` can surface as overflow ambiguity.

## Test and Build Signals

The file references UI tests for recursive self-normalization, cycle behavior, higher-ranked leak checks, and coinductive sized cases. Good coverage should include root evaluation, erased retry decisions, opaque type storage changes, ambiguous stalled-goal reuse, normalization nested-goal uplift, region leak checks, assumptions-on-binders mode, and proof-tree query evaluation. Build signals come from extensive generic trait bounds over `SolverDelegate`, `Interner`, canonical response types, and type folding/visiting APIs.
