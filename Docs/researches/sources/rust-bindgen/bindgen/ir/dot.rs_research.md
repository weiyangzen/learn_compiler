# Research: sources/rust-bindgen/bindgen/ir/dot.rs

## Purpose
`dot.rs` emits a Graphviz DOT visualization of bindgen's IR graph. It is diagnostic infrastructure for inspecting items, attributes, and traced dependency edges.

## Important APIs/data structures
- `DotAttributes` is implemented by IR nodes/kinds that can write HTML table rows describing themselves.
- `write_dot_file(ctx, path)` writes one node per context item, traced dependency edges, and dotted module-child edges.

## Control flow
- `write_dot_file` opens the target path, writes `digraph {`, then iterates `ctx.items()`.
- Each item is colored black when allowlisted and gray otherwise.
- The item writes its own attributes through `item.dot_attributes`.
- The item's `Trace` implementation emits typed graph edges with labels from `EdgeKind`; any I/O error captured inside the trace closure is returned.
- Module children are additionally written as dotted gray edges, separate from normal trace edges.

## Dependencies
This file depends on `BindgenContext`, `ItemId`, `Trace`, filesystem I/O, `Write`, and `Path`. It relies on `Item`, `ItemKind`, `Module`, `Function`, `Type`, and `Var` implementing `DotAttributes` elsewhere.

## Integration points
- The context must already have allowlisted items available; `ctx.allowlisted_items()` asserts codegen phase.
- `Trace` implementations across IR types determine which semantic dependencies are visible in the graph.
- Module child edges expose containment even though module children are not followed during normal allowlist traversal.

## Risks
- Attribute strings are manually written into HTML-like DOT labels; unescaped names from other implementations can break DOT output.
- The function assumes codegen-phase state because it queries allowlisted items and opacity through item attributes.
- Trace closure error handling stores one error and short-circuits later visits, so partial files can be produced on I/O failure.

## Test/build signals
- There are no local tests.
- Build coverage comes from implementations of `DotAttributes` compiling consistently.
- Operational verification is generating a DOT file after codegen preparation and rendering it with Graphviz.
