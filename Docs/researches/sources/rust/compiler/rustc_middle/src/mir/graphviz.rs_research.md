# Research: sources/rust/compiler/rustc_middle/src/mir/graphviz.rs

## Purpose
This file writes Graphviz DOT output for all MIR bodies in a crate or for a single MIR body.

## Important APIs/Data Structures
`write_mir_graphviz` writes crate-level MIR graphs. `write_mir_fn_graphviz` writes one body, optionally as a subgraph. Private `write_graph_label` builds the function signature, locals, temporaries, and debug-variable label. `escape` wraps debug formatting with Graphviz HTML escaping.

## Control Flow
`write_mir_graphviz` collects MIR keys, skips trivial consts, emits both optimized MIR and CTFE MIR for const fns, otherwise emits instance MIR, and wraps multiple bodies in a crate-level `digraph`. `write_mir_fn_graphviz` builds Graphviz settings from session font/dark-mode options, writes a label string, converts the MIR body to a generic graph, and delegates DOT emission to `gsgdt`. `write_graph_label` prints argument types, return type, local declarations, and debug info.

## Dependencies
The file depends on `gsgdt::GraphvizSettings`, `rustc_graphviz` escaping, `generic_graph::mir_fn_to_generic_graph`, MIR body APIs, `TyCtxt` queries, and `std::io::Write`.

## Integration Points
Compiler debugging flags and tooling that request MIR graph output use these functions. It integrates optimized MIR, CTFE MIR, and instance MIR query results into a single DOT stream.

## Risks
The code contains a FIXME around an unwrap while writing graph labels. Large crates can generate very large DOT output. Type/debug formatting can expose verbose internals. Query selection must keep const fn CTFE output distinct from optimized MIR.

## Test/Build Signals
Graphviz smoke tests should verify single-body and multi-body output, const fn dual output, dark-mode attributes, escaped type/debug names, and skipping trivial consts. Build validates query method availability and `gsgdt` integration.
