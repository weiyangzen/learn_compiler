# Research: sources/rust/compiler/rustc_next_trait_solver/src/solve/eval_ctxt/probe.rs

## Purpose

This file implements probe contexts for speculative solver work. Probes let the solver evaluate a candidate or nested path using cloned inference state, inspect instrumentation, and opaque-access tracking, then keep only the result and selected side effects that are safe to propagate.

## Important APIs and Data Structures

- `ProbeCtxt<'me, 'a, D, I, F, T>` wraps a mutable `EvalCtxt`, a closure that maps a result to an inspect `ProbeKind`, and a phantom result type.
- `TraitProbeCtxt<'me, 'a, D, I, F>` specializes probes that produce `CanonicalResponse<I>` and package them into `Candidate<I>`.
- `enter`, `enter_without_propagated_nested_goals`, and `enter_single_candidate` define how nested solver state is initialized and finalized.
- `probe`, `probe_builtin_trait_candidate`, and `probe_trait_candidate` are the `EvalCtxt` entry points.

## Control Flow

`enter_single_candidate` starts by checking whether opaque access state already requires bailing. It tells the search graph a single candidate is starting, runs a probe, then captures candidate-head usage information with `finish_single_candidate`.

`enter_inner` builds a nested `EvalCtxt` that shares delegate, canonical variable info, current goal kind, max input universe, opaque storage baseline, search graph, origin span, and taint state. Its nested goals are either copied from the outer context or replaced with an explicit list. Inspect state is moved into a nested probe. The delegate-level `probe` call runs the closure with rollback semantics. Afterward, opaque accesses are merged back into the outer context, rerun results are mapped, inspect final state and kind are recorded if enabled, and the finished inspect builder is returned to the outer context.

Trait probes call `enter_single_candidate`, then build a `Candidate` with source, canonical response, and candidate-head usages.

## Dependencies

This file depends on `EvalCtxt` internals, `SolverDelegate::probe`, `AccessedOpaques`, search-graph candidate-head usage tracking, and `inspect` proof-tree builders. It also depends on the solver's `CandidateSource`, `BuiltinImplSource`, `NoSolutionOrRerunNonErased`, and candidate structs.

## Integration Points

- Candidate assembly uses `probe_trait_candidate` and `probe_builtin_trait_candidate` for impls, builtins, assumptions, and rigid-alias candidates.
- `effect_goals.rs` and `normalizes_to/mod.rs` both rely on these probes to isolate candidate-specific constraints.
- Inspect integration records nested probes only when proof-tree building is active, avoiding overhead in noop mode.
- Search graph integration records candidate-head usages so cycle and cache logic can reason about which candidate heads were touched.

## Risks

Probe state sharing is deliberate and delicate. Sharing the search graph is required for cycle detection, but inference changes must remain rollbackable through `delegate.probe`. Forgetting to merge `opaque_accesses` would hide rerun requirements; merging too much solver state would leak speculative constraints. The optional propagation of outer nested goals affects which obligations are considered inside probes, so using `enter_without_propagated_nested_goals` in the wrong place could change semantics.

## Test and Build Signals

Coverage should exercise candidate probing with successful candidates, failed candidates, rerun-non-erased exits, opaque access bails, and proof-tree enabled versus noop modes. Build signals include the strict lifetime and generic constraints tying nested `EvalCtxt` to the same search graph and delegate.
