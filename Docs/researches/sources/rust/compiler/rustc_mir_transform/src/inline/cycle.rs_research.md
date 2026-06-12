# Research: sources/rust/compiler/rustc_mir_transform/src/inline/cycle.rs

## Purpose
`inline/cycle.rs` provides MIR callgraph cycle detection for the inliner. It answers whether optimizing or inlining a local root body could recursively require the root again, and supplies the list of local callees involved in such cycles so `inline.rs` can avoid inlining them.

## Important APIs and Data Structures
- `should_recurse(tcx, callee)` decides whether a callee instance can participate in inliner-driven MIR recursion.
- `process` recursively walks `tcx.mir_inliner_callees` and tracks whether each instance reaches the root.
- `mir_callgraph_cyclic(tcx, root) -> Option<UnordSet<LocalDefId>>` is the public query-style entry point.
- `mir_inliner_callees(tcx, instance) -> &'tcx [(DefId, GenericArgsRef<'tcx>)]` extracts direct MIR call targets for an instance.
- Data structures include `FxHashMap` for seen instances and recursion counts, `FxHashSet` for involved locals, `FxIndexSet` for unique callee lists, and `UnordSet` for unordered query output.

## Control Flow
`mir_callgraph_cyclic` builds a post-analysis typing environment and root instance, reduces the compiler recursion limit to avoid solver overflows, and calls `process`. `process` iterates the caller's recorded callees, instantiates and normalizes generic arguments in the caller context, resolves the callee instance, marks direct reaches to the root, skips constructors and non-recursive instance kinds, and recurses while staying within the per-def recursion limiter. When a recursive callee reaches the root, local callees are added to the involved set.

`mir_inliner_callees` obtains the MIR body from promoted local MIR for local item instances or `instance_mir` for external/shim instances. It scans call terminators for direct `FnDef` operands and special-cases `const_eval_select` by recording the runtime function argument instead.

## Dependencies
The module depends on `TyCtxt` instance resolution, MIR call terminators, `InstanceKind` classification, recursion limits, stack-growth protection through `ensure_sufficient_stack`, pass gating through `pm::should_run_pass`, and `ForceInline::should_run_pass_for_callee`.

## Integration Points
`inline.rs` calls `tcx.mir_callgraph_cyclic` from `check_mir_is_available` for local callees to avoid optimized-MIR query cycles. The callee extraction query feeds the recursive walk. The logic mirrors inline eligibility enough to avoid walking functions whose MIR will not be requested by the inliner.

## Risks
The main risk is either missing a potential query cycle or bailing out too often and suppressing useful inlining. The code is conservative for MIR-unavailable items, virtual/intrinsic instances, constructors, and parameterized drop shims. It returns `None` on recursion-limit exhaustion, which `inline.rs` treats as a reason not to inline.

## Test and Build Signals
Signals include inliner tests for direct and indirect recursion, polymorphic recursion, `const_eval_select`, shims, constructors, local versus external callees, and recursion-limit bailout. Query-cycle ICEs or unexpectedly missing inlining are the primary regression indicators.
