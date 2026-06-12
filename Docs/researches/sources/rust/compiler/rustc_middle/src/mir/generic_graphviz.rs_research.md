# Research: sources/rust/compiler/rustc_middle/src/mir/generic_graphviz.rs

## Purpose
This file provides a generic Graphviz DOT writer for any rustc graph implementing directed graph, successor, and start-node traits.

## Important APIs/Data Structures
`GraphvizWriter<'a, G, NodeContentFn, EdgeLabelsFn>` stores a graph reference, graph/subgraph naming state, optional graph label, and callbacks for node content and edge labels. `new`, `set_graph_label`, `write_graphviz`, and `write_node` are public methods.

## Control Flow
`write_graphviz` chooses `digraph` or `subgraph`, emits graph/node/edge attributes using session font and dark-mode options, writes the optional graph label, then traverses reachable nodes in postorder twice: first for nodes, then for edges. `write_node` emits a pseudo-HTML table with a header and escaped content rows. `write_edges` pairs each successor with an optional label by index. `write_graph_label` emits an escaped multiline label.

## Dependencies
The writer depends on `rustc_data_structures::graph` traits and postorder iteration, `rustc_graphviz::escape_html`, `TyCtxt` for session options, and `std::io::Write`.

## Integration Points
It is a reusable rendering utility for compiler graph types. The comments note potential future migration of MIR graph rendering to this generic implementation. It integrates with session-level Graphviz font and dark-mode settings.

## Risks
Only nodes reachable from `start_node` are emitted. Edge labels must be supplied in the same order as `graph.successors`; mismatches silently become blank labels or wrong labels. Node names use debug output plus graph name and must be valid enough for DOT. The generic header styling cannot represent MIR-specific cleanup colors without extension.

## Test/Build Signals
Graph rendering tests should cover dark mode, labels with escapable HTML characters, subgraph output, missing edge labels, and graphs with unreachable nodes. Compilation against graph trait bounds validates generic API compatibility.
