# Research: sources/rust/compiler/rustc_type_ir/src/search_graph/mod.rs

## Purpose

This file implements the trait solver search graph: caching, recursion-depth handling, cycle detection, provisional results, fixpoint iteration, and proof-tree-aware evaluation. It is the central correctness layer that makes cyclic trait solving deterministic and cache-safe.

## Important APIs/data structures

- `Cx` abstracts the solver context for fuzzing and compiler integration. It supplies input/result types, tracked values, cached-task execution, global cache access, and concurrency assertions.
- `Delegate` supplies solver-specific policy: provisional cache enablement, validation scopes, proof-tree no-op checks, overflow behavior, initial provisional results, ambiguity propagation, and actual goal computation.
- `PathKind` classifies cycle paths as `Inductive`, `Unknown`, `Coinductive`, or `ForcedAmbiguity`.
- `CandidateHeadUsages`, `HeadUsages`, `CycleHead`, and `CycleHeads` track how goals depend on cycle heads.
- `PathsToNested` and `NestedGoals` record which nested goals a cached computation accessed and through what path kinds.
- `ProvisionalCacheEntry` stores computed non-root cycle participants that still depend on stack cycle heads.
- `EvaluationResult` preserves result, required depth, overflow status, cycle heads, and nested goals across reruns.
- `SearchGraph<D, X>` owns the root depth, evaluation stack, and provisional cache.

## Control flow

`evaluate_goal` first computes remaining depth. On exhaustion it returns a delegate-provided stack-overflow result and marks the parent as overflow-dependent. It then checks the provisional cache, then the global cache unless proof-tree construction or validation disables normal cache use. If no cache applies, it detects cycles on the current stack. Only then does it push a new `StackEntry` and run `evaluate_goal_in_task` inside `Cx::with_cached_task`.

When a nested evaluation finishes or hits a cache, `update_parent_goal` lazily propagates required depth, overflow, cycle-head dependencies, candidate usages, and nested-goal paths to the parent stack entry.

Cycles are detected by `check_cycle_on_stack`. It computes the completed `PathKind`, updates parent cycle dependencies, and returns either the existing provisional result or a delegate-provided initial provisional result.

`evaluate_goal_in_task` repeatedly calls `D::compute_goal`. If the goal is not a cycle head, it finalizes immediately. If it is a cycle head, it checks for a fixpoint. Ambiguity, no-use cycles, and fixpoint-step overflow terminate early with rebasing. Otherwise it clears dependent provisional entries, stores the last result as the next provisional result, and reruns.

`rebase_provisional_cache_entries` adjusts provisional entries when a cycle head is popped, validating that path kinds remain stable and tainting dependent entries with ambiguity or overflow when the popped head did not reach a clean fixpoint.

## Dependencies

The file depends on `stack.rs` for stack storage and `global_cache.rs` for final-result caching. It uses `HashMap`, `BTreeMap`, `bitflags`, tracing, and nightly-only encode/hash derives. It is intentionally independent from `Interner`; all solver-specific semantics come through `Cx` and `Delegate`.

## Integration points

Concrete trait solver evaluation plugs in through `Delegate::compute_goal` and the policy hooks. Proof tree generation uses `evaluate_root_goal_for_proof_tree`, which avoids normal global-cache shortcuts for inspectable computations. The global cache interacts with incremental dependency tracking through `Cx::with_cached_task`, `mk_tracked`, and `get_tracked`.

## Risks

This is a high-risk correctness component. Global cache entries must be unobservable, so `NestedGoals` and `candidate_is_applicable` must reject entries that would see stack cycles or provisional cache hits if recomputed. Provisional cache rebasing is subtle: wrong path-kind comparison can reuse a result for a different cycle shape. Overflow changes available depth for nested goals and can hide cycles, so overflow metadata must propagate. Fixpoint limits trade completeness for termination.

## Test/build signals

The file explicitly points to external search-graph fuzzing as a validation strategy. In-tree signals should include next-solver cycle tests for inductive/coinductive cycles, overflow-hidden cycles, provisional cache hits, global-cache validation, proof-tree evaluation, candidate usage ignoring, and fixpoint reruns for all cycle heads.
