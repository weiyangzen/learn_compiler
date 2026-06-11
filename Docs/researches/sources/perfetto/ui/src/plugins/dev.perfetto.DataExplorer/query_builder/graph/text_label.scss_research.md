# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/text_label.scss

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/text_label.scss`
- Purpose: textarea styling for freeform graph labels.
- Important configuration: full-width, no border/background chrome, auto-resize-friendly, `:read-only` uses move cursor, editable mode uses text cursor.
- Dependencies: CSS only.
- Integration role: supports `createEditableTextLabels` editable labels inside the graph canvas.
- Risks: none obvious beyond standard textarea sizing/overflow tradeoffs.
- Study notes: styling assumes drag is handled externally when the textarea is readonly.
