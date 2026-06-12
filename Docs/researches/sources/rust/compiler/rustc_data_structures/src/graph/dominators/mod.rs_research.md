# Research: sources/rust/compiler/rustc_data_structures/src/graph/dominators/mod.rs

## Purpose

`graph/dominators/mod.rs` computes immediate and transitive dominators for control-flow graphs, with a fast representation for one- and two-node path graphs and a Lengauer-Tarjan-style general algorithm.

## Important APIs/Data Structures

- `Dominators<Node>` stores either `Kind::Path` or `Kind::General(Inner<Node>)`.
- `dominators` is the public entrypoint for `ControlFlowGraph`.
- `dominators_impl` computes preorder mappings, semidominators, buckets, immediate dominators, and dominator-tree access times.
- Query methods: `is_reachable`, `immediate_dominator`, `dominates`, and `strictly_dominates`.
- Internal helpers include `eval`, `compress`, `is_processed`, and `compute_access_time`.

## Control Flow

`dominators` first recognizes small path graphs. The general path performs an explicit DFS from the start node to assign preorder IDs and parents, then processes vertices in reverse preorder to compute semidominators and partial immediate dominators using bucket processing and link-eval compression. A forward pass finalizes unresolved idoms, maps them back to graph node IDs, clears the start node idom, and computes DFS intervals over the dominator tree so dominance queries become interval containment checks.

## Dependencies

The module depends on graph traits from `graph/mod.rs`, `rustc_index` index vectors and index newtypes, and `smallvec` for nonrecursive compression stacks.

## Integration Points

It is the dominator implementation used by MIR and other compiler CFG analyses through the shared graph trait API.

## Risks

The algorithm ignores predecessors unreachable from the start node, which is intentional but important for callers interpreting `None`. `Kind::Path` assumes dense node indices starting at zero. Incorrect graph trait implementations with nondense indices or missing predecessors will produce wrong dominators.

## Test/Build Signals

Signals are the included dominator tests for diamond, paper examples, immediate and transitive dominance, plus MIR analysis tests that rely on dominance. Performance-sensitive signals are large CFG compile benchmarks.
