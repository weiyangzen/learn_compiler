# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/text_label.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/text_label.ts`
- Purpose: turns serializable label data into `NodeGraph` labels with editable textarea content.
- Important symbols: `autoResizeTextarea`, `createEditableTextLabels`.
- Dependencies: Mithril, `Label` type from `nodegraph`.
- Integration role: bridges graph label persistence (`TextLabelData`) with interactive rendering/edit state.
- Risks: `ondblclick` adds edit mode and immediately focuses the existing target, but readonly state flips only after redraw; generally okay, but timing-sensitive. `oninput` updates text without invoking `onTextChange`; persistence happens on blur/change, so in-progress edits are not externally synchronized.
- Study notes: event propagation is intentionally stopped during editing to prevent graph drag/delete shortcuts from acting on the label.
