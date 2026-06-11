# Research: sources/perfetto/ui/src/widgets/tree.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/tree.scss`
- Purpose: CSS-only tree/table presentation with expandable rows, loading indicator, nested child grids, and an alternate bordered table variant.
- Key styling/config: `.pf-tree` is a two-column CSS grid; node state classes `pf-collapsed`, `pf-expanded`, `pf-loading` drive gutter caret/spinner; `.pf-tree-children` uses `subgrid` and left rule/indent; `.pf-tree--bordered` converts the tree into card/table styling.
- Integration: expects DOM to emit `pf-tree-node`, `pf-tree-left`, `pf-tree-right`, `pf-tree-gutter`, and child containers with sibling ordering such that `pf-collapsed + .pf-tree-children` can hide descendants.
- Risks/study notes: bordered variant hardcodes deeper nested left padding for only a few levels; `subgrid` support is browser-dependent; embedded spinner references `pf-spinner-rotation` by name, coupling this stylesheet to spinner keyframes defined elsewhere.
