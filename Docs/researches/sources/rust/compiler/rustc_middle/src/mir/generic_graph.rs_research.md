# Research: sources/rust/compiler/rustc_middle/src/mir/generic_graph.rs

## Purpose
This file converts an MIR body into a generic `gsgdt::Graph` representation suitable for Graphviz rendering.

## Important APIs/Data Structures
`mir_fn_to_generic_graph` is the main converter. It emits `gsgdt::Node` values for basic blocks and `gsgdt::Edge` values for terminator successors. `bb_to_graph_node` builds node content and styling. `graphviz_safe_def_name` creates a DOT-safe name from crate and def-index numbers. Private `node` combines a block index and safe def name.

## Control Flow
The converter derives a graph name from the body source def id, reads dark-mode settings from session options, maps each basic block to a graph node, then walks terminator successors and formatted successor labels to create edges. `bb_to_graph_node` marks cleanup blocks with distinct colors, renders statements using debug formatting, appends the terminator head, and constructs a styled node.

## Dependencies
The file depends on `gsgdt::{Graph, Node, Edge, NodeStyle}` and `crate::mir::*` for MIR body, basic blocks, terminators, def ids, and type context.

## Integration Points
`mir/graphviz.rs` calls `mir_fn_to_generic_graph` before rendering DOT through `gsgdt`. The graph uses names compatible with Graphviz and styles aligned with session dark-mode configuration.

## Risks
Node identifiers must remain DOT-safe and unique across functions in multi-MIR graphs. The converter assumes each terminator's successors align with `fmt_successor_labels`. Debug formatting of statements can be verbose or unstable across compiler changes. Cleanup coloring is duplicated conceptually with other graph renderers.

## Test/Build Signals
Graphviz output tests or snapshot tests for MIR with branches, cleanup blocks, and multiple terminator kinds validate graph shape. Build signals include successful compilation against the `gsgdt` API and MIR terminator formatting methods.
