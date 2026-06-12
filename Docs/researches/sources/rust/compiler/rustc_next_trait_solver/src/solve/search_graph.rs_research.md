# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/search_graph.rs

## Purpose

This file adapts the generic `rustc_type_ir::search_graph` engine to the next trait solver. It defines provisional cycle results, overflow behavior, ambiguity propagation, proof-tree integration, and the callback that computes canonical goals through `EvalCtxt`.

## Important APIs and Data Structures

- `SearchGraphDelegate<D>` is a zero-sized adapter used to implement `search_graph::Delegate` without coherence conflicts.
- `SearchGraph<D>` aliases the generic search graph instantiated with this delegate.
- Associated constants configure provisional caching, fixpoint step limit, and stack-overflow depth division.
- Delegate methods include `initial_provisional_result`, `is_initial_provisional_result`, `stack_overflow_result`, `fixpoint_overflow_result`, `is_ambiguous_result`, `propagate_ambiguity`, and `compute_goal`.

## Control Flow

Cycle handling starts by choosing an initial provisional result based on `PathKind`. Coinductive cycles provisionally succeed with no constraints. Unknown and forced-ambiguity cycles return overflow ambiguity. Inductive cycles return `NoSolution` except in coherence, where they return overflow ambiguity to avoid unsound incorrect errors while behavior settles.

The search graph can recognize whether a cached result still has the shape of an initial provisional result by checking for no inference or external constraints and inspecting certainty. Ambiguous no-constraint results can be propagated to dependent goals.

When a canonical goal must actually be computed, `compute_goal` enters `EvalCtxt::enter_canonical`, invokes `ecx.compute_goal`, maps `NoSolutionOrRerunNonErased` to the query-level result shape, records the query result for inspect output unless erased rerun short-circuits, and runs under `ensure_sufficient_stack`.

## Dependencies

The file depends on `rustc_type_ir::search_graph`, canonical input and query response types, `AccessedOpaques`, `TypingMode`, and solver helpers from `solve/mod.rs`. It also depends on `response_no_constraints_raw` for constructing provisional and overflow responses.

## Integration Points

- `EvalCtxt::enter_root` creates a `SearchGraph<D>`.
- `EvalCtxt::evaluate_goal_raw` calls `search_graph.evaluate_goal`.
- Proof-tree evaluation uses this delegate's `ProofTreeBuilder` type.
- `step_kind_for_source` in `eval_ctxt/mod.rs` determines which `PathKind` this file receives for nested goals.

## Risks

Cycle semantics are centralized here and are intentionally conservative in coherence. Changing provisional results can affect both soundness and inference. The helper checks only accept no-constraint responses as provisional or ambiguous; adding constraints to such responses would prevent search-graph recognition. Rerun-non-erased handling deliberately bypasses inspect recording, so proof-tree behavior differs for that short-circuit.

## Test and Build Signals

Tests should cover coinductive success cycles, inductive failure cycles, unknown-cycle ambiguity, coherence-specific inductive overflow ambiguity, stack overflow, fixpoint overflow, and ambiguous-result propagation. Build signals include correct implementation of every `search_graph::Delegate` associated type and method.
