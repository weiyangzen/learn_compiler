# Research: sources/rust/compiler/rustc_graphviz/src/lib.rs

## Purpose
This file implements a generic Graphviz DOT renderer. Instead of owning a graph representation, it exposes traits that client graph types implement to provide graph identity, nodes, edges, labels, styles, shapes, and source/target relationships.

## Important APIs and Data Structures
`LabelText<'a>` represents normal labels, Graphviz escString labels, and raw HTML labels. `Style` enumerates common node/edge style names and maps them to DOT strings. `Id<'a>` validates and stores strict DOT-compatible identifiers. `Labeller<'a>` supplies graph ID, node IDs, node labels, edge labels, optional node shape, and optional styles. `GraphWalk<'a>` supplies `nodes`, `edges`, `source`, and `target`; `Nodes` and `Edges` are `Cow` aliases so implementors can return owned vectors or borrowed slices. `RenderOption` controls omitted labels/styles, font name, and dark theme.

## Control Flow
`render` delegates to `render_opts` with no options. `render_opts` writes the `digraph` header, optional global graph/node/edge attributes, then iterates nodes and edges. For each node it writes the node ID, optional label, optional style, and optional shape. For each edge it resolves source and target node IDs and writes optional label and style. `LabelText::to_dot_string` selects escaping behavior depending on label kind, and `Id::new` rejects empty, digit-leading, or non-alphanumeric/underscore names.

## Dependencies
The file uses only the standard library: `std::borrow::Cow`, `std::io`, and `std::io::prelude::*`. Its documentation links to Graphviz and DOT language references but does not depend on external crates.

## Integration Points
Compiler subsystems can implement `Labeller` and `GraphWalk` for their own graph structures and write DOT output to any `Write`. The test module is included with `#[cfg(test)]`. Consumers can use render options to suppress noisy labels/styles or make output readable with font and dark-theme global attributes.

## Risks
`HtmlStr` performs no escaping, so callers must use `escape_html` themselves when rendering untrusted or arbitrary text. `Id::new` accepts only a strict subset of DOT IDs. The renderer emits repeated bracketed attributes rather than a broader DOT attribute syntax and does not expose all Graphviz layout features. Label escaping differences between `LabelStr` and `EscStr` are subtle and can produce invalid or visually surprising DOT if callers choose the wrong variant.

## Test/Build Signals
The local unit tests cover empty graphs, node and edge rendering, styles, partial labels, cycles, escString line alignment, and ID validation. Additional signals are doctest compilation of documented examples and downstream compiler tools that render graph visualizations.
