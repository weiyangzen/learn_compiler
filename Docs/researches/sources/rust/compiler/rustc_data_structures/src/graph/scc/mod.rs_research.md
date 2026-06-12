# Research: sources/rust/compiler/rustc_data_structures/src/graph/scc/mod.rs

## Purpose

`graph/scc/mod.rs` computes strongly connected components and the resulting SCC DAG using an iterative Tarjan-style algorithm, with optional commutative annotations per SCC.

## Important APIs/Data Structures

- Traits `Annotation` and `Annotations<N>` define merge behavior and SCC annotation storage.
- `Sccs<N, S>` maps graph nodes to SCC indices and stores compact successor ranges in `SccData`.
- Public methods include `new`, `new_with_annotation`, `scc_indices`, `num_sccs`, `all_sccs`, `scc`, `successors`, and `reverse`.
- `Sccs` implements `DirectedGraph`, `NumEdges`, and `Successors` over SCC indices.
- Construction state uses `NodeState`, `WalkReturn`, node/successor stacks, and an `FxHashSet` for duplicate successor elimination.

## Control Flow

Construction iterates all graph nodes, starting a DFS for unvisited nodes. The walk maintains explicit frames instead of recursion, records each node's stack depth, detects back edges as cycles, merges annotations for cycle members and reachable completed SCCs, and creates an SCC when a frame's minimum reachable depth equals its own depth. Nodes below a cycle root are represented with `InCycleWith` links that `find_state` path-compresses. Completed SCC successors are deduplicated before `SccData::create_scc` stores their compact range.

## Dependencies

The module depends on graph traits, `VecGraph` for reverse DAG construction, `IndexVec`/`IndexSlice`, `FxHashSet`, `tracing`, and standard debug/phantom/range utilities.

## Integration Points

It is the shared SCC engine for compiler dependency graphs and dataflow-style analyses that need SCC condensation and dependency-order traversal.

## Risks

Annotation merge operations must commute; noncommutative annotations can produce order-dependent results. The path-compression state machine is complex and relies on dense graph node indices. Duplicate successor removal uses a reusable hash set, so SCC index hashing must be correct.

## Test/Build Signals

Signals include the extensive SCC unit tests for diamonds, large SCCs, multiple SCCs, path-compression cases, deep linear graphs, annotation propagation, and bug regressions, plus benchmarks for large graphs.
