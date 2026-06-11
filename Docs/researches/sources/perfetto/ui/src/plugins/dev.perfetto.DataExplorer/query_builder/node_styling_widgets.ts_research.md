# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_styling_widgets.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_styling_widgets.ts`
- Purpose: helper render functions/components for consistent node-details UI.
- Important symbols: `NodeDetailsContent`, `NodeTitle`, `NodeDetailsMessage`, `NodeDetailsText`, `NodeDetailsSpacer`, `ColumnName`, `NarrowTextInput`.
- Dependencies: Mithril, `classNames`, shared `TextInput`.
- Integration role: convenience layer to keep node detail implementations visually uniform without repeating wrapper markup.
- Risks: thin wrappers only; primary risk is divergence if consumers bypass them and styling becomes inconsistent.
- Study notes: `NarrowTextInput` composes `TextInput` while force-appending a narrow-width class.
