# Research: sources/ninja/src/command_collector.h

## Purpose

`command_collector.h` defines `CommandCollector`, a small graph walker used by the `compdb-targets` tool to collect commands that build the transitive inputs of selected target nodes.

## Important APIs and Data Structures

- Public API: `CollectFrom(const Node* node)`.
- Public result storage: `std::vector<Edge*> in_edges`.
- Internal visited sets: `visited_nodes_` and `visited_edges_`.
- The walker reads `Node::in_edge()`, `Edge::inputs_`, and `Edge::is_phony()`.

## Control Flow

`CollectFrom()` asserts the node is non-null, deduplicates by node, then follows the node's incoming edge. If the edge has not already been visited, it recursively collects all input nodes. After visiting prerequisites, it appends the edge unless the edge is phony. This post-order traversal preserves a requisites-before-dependents order.

## Dependencies

The header includes `graph.h`, `cassert`, `unordered_set`, and `vector`. It is header-only and depends on the graph structures' public fields and methods.

## Integration Points

The result feeds compilation database generation for selected targets. Phony edges are traversed but omitted, which lets aliases and aggregate targets reveal real compilation commands without producing fake command entries.

## Risks

Recursive traversal can be deep for large graphs. The public `in_edges` vector is mutable, so callers can alter results after collection. Ordering depends on `edge->inputs_` order and the post-order recursion, while deduplication suppresses repeated edges.

## Test and Build Signals

Signals should come from compdb-targets tests or command-line tool tests that verify deterministic ordering, phony traversal, and duplicate suppression. Compile signals catch graph API changes because this header directly reads `Edge` and `Node` members.
