# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/graph.scss

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/graph.scss`
- Purpose: minimal graph-surface styling for the node canvas area and its control overlay.
- Important symbols/configuration: `.pf-exp-node-graph`, nested `.pf-canvas`, and `.pf-exp-node-graph__controls`.
- Dependencies/integration: imports the global theme and expects a child canvas element that fills height.
- Behavior: graph area is full-height, relative-positioned, overflow-hidden, with absolute controls pinned top-left.
- Risks: styling is intentionally sparse; deeper graph visuals/layout must come from other graph/node SCSS files.
- Study notes: contrast with `builder.scss`: this file styles the inner graph container, while the outer layout and floating warnings/buttons are handled higher up.
