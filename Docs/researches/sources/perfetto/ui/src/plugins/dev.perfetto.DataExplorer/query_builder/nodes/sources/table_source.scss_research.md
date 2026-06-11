# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/table_source.scss

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/table_source.scss`
- Purpose: styling for table source details and reusable table-description rendering.
- Important selectors: `.pf-stdlib-table-node .pf-details-box`, `.pf-exp-table-description table/th/td`.
- Dependencies: shared `../../common` and CSS variables like `--pf-color-border`.
- Integration role: supports both table-source informational panels and join-modal table description reuse.
- Risks: plain table styling only; no responsive/mobile adaptation is visible.
- Study notes: the nested `.pf-exp-table-description` comment explicitly says the style is shared outside the node itself.
