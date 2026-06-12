# Research: sources/sparse/gvpr/subg-fwd

## Purpose
`gvpr/subg-fwd` is a forward graph-slicing script for sparse/Graphviz output. It extracts the forward-reachable partition from the entry point of the function named with `-a functionname`.

## Important APIs/Data Structures
- Uses gvpr graph, node, edge, and attribute access.
- `find_owner()` locates the immediate function subgraph containing a node.
- Creates an output subgraph named `incoming-<function>`.
- Uses a temporary `return-edges` graph to hold elided return edges.
- Consumes function subgraph attributes `fun` and `ep`, node attributes `op`, `split`, `indegree`, and edge attributes `op`.

## Control Flow
During `BEG_G`, it sets `$tvtype = TV_fwd`, finds the subgraph whose `fun` attribute matches `ARGV[0]`, sets `$tvroot` to its `ep` node, and marks that node filled. It preserves external-function nodes, moves irrelevant return edges into the temporary graph so traversal does not follow them, recovers the elided return edge for target nodes reached by traversal, copies relevant nodes into the output subgraph while preserving their owner subgraphs, induces edges, and writes the reduced graph.

## Dependencies
Requires Graphviz `gvpr` and DOT input compatible with sparse's graph emitter. It has no C build dependencies.

## Integration Points
It is used after `graph.c` emits the whole call/CFG graph, either directly or after `return-paths`. The documented pipeline is `graph ... | return-paths | subg-fwd -a functionname` or `graph ... | subg-fwd`.

## Risks
Output correctness depends on stable function subgraph attributes, edge direction, and node naming. If the requested function is absent, the script exits with an error. Return-edge recovery assumes each target node has one return edge in the temporary graph.

## Test/Build Signals
Exercise on a small DOT graph with `fun` and `ep` attributes, branches, external calls, split call target nodes, and return edges from `return-paths`. Expected signal is valid DOT for the requested function's forward partition and an explicit error for an unknown function name.
