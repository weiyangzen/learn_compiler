# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/counters/node_flow.rs

## Purpose
This module implements the coverage counter allocation algorithm over a balanced-flow graph. It determines which nodes need physical counters and which can be represented as expressions over other physical counters.

## Important APIs/data structures
The public functions are `node_flow_data_for_balanced_graph` and `make_node_counters`. `NodeCounters` stores per-node `CounterTerm` lists. Internally, `SpantreeBuilder` uses union-find supernodes, successor supernode mapping, span-tree edges, an unvisited bitset, a path buffer, and in-progress counter terms. `SpantreeEdge` records whether an edge is reversed, which node claimed it, and its parent supernode.

## Control flow
`node_flow_data_for_balanced_graph` merges each node's successors into a single supernode using union-find, snapshots the forest, and records each node's canonical successor supernode. `make_node_counters` visits nodes in caller-supplied priority order. For each node, the builder rotates the span tree so its supernode is the root, compares it with the successor supernode's root, and either adds a claimed span-tree edge or assigns the node a physical counter. When assigning a physical counter, it walks the span-tree path and adds positive or negative terms to expressions for nodes that claimed edges. `finish` asserts every node was visited and every node has terms.

## Dependencies
It depends on graph successor traits, `UnionFind`, `DenseBitSet`, `IndexVec`, MIR coverage `NodeFlowData`, and coverage operation `Op`.

## Integration points
`coverage/counters.rs` feeds this module with a balanced-flow coverage graph and a priority list. The resulting `NodeCounters` are later transcribed into `CovTerm` counters and expressions for BCBs.

## Risks
The input graph must be balanced and every node must have at least one out-edge; otherwise successor reduction panics. Priority order materially changes which nodes get physical counters. Span-tree edge reversal is subtle; incorrect sign handling produces invalid counter expressions.

## Test/build signals
The included test module exercises the Knuth-Stevenson example. Additional signals should cover different priority orders, self-loops, merged successor sets, reversed span-tree paths, and assertion behavior when nodes are missing or duplicated.
