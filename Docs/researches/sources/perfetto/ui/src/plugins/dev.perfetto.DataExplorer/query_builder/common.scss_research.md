# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/common.scss

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/common.scss`
- Purpose: shared SCSS primitives for builder inputs, nodes, editors, round action buttons, and hotkey labels.
- Important symbols/configuration: `.pf-exp-input`, `.pf-exp-node`, `.pf-exp-editor`, `.pf-qb-round-action-button`, `.pf-exp-menu-label-with-hotkey`.
- Dependencies/integration: imports theme variables from `assets/theme`; reused widely across builder subcomponents.
- Risks: `.pf-exp-node` caps width at `300px`, which may constrain richer node UIs unless overridden. Shadow/spacing are centralized here, so visual changes propagate widely.
- Study notes: selected/dragging node styling is standardized here, not in graph-specific SCSS.
