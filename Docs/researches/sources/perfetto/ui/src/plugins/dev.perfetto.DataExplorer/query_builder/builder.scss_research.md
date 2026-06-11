# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/builder.scss

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/builder.scss`
- Purpose: top-level SCSS aggregator and layout styling for the Data Explorer query builder shell, side panels, floating controls, landing/navigation cards, examples modal, and error popup.
- Important symbols/configuration: CSS custom property `--pf-qb-side-panel-width: 60px` is explicitly shared with TypeScript; main area uses a 4-column grid (`graph`, `resize handle`, `explorer`, `side panel`).
- Dependencies/integration: imports all major sub-stylesheets (`graph`, `node_box`, node-specific SCSS, widgets, join/table/function lists), so it acts as the styling entrypoint for the builder UI.
- Risks: TS/SCSS coupling on side panel width can drift. Some widths/heights are hard-coded (`60px` buttons, `280px` recent graph scroll area, `800px` example grid max), so responsive behavior depends on surrounding layout holding up.
- Study notes: `explorer-collapsed` only hides the resize handle and explorer border; width is controlled from TS inline styles, not SCSS.
