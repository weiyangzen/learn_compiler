# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_node.scss

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_node.scss`
Purpose: minimal styling for the add-columns node summary list.

Important symbols/configuration:
- `.pf-added-columns-list`: vertical flex list with 8px spacing and vertical padding.
- `.pf-section-spacer`: 8px top margin used between joined-column and computed-column detail blocks.

Dependencies:
- Pure SCSS; no imports.

Integration role:
- Supports `renderAddedColumnsList()` and `nodeDetails()` layouts in `AddColumnsNode`.

Risks:
- Very local styling only; no obvious logic risk.

Study notes:
- Indicates the node relies on existing shared list-item styling elsewhere and adds only spacing here.
