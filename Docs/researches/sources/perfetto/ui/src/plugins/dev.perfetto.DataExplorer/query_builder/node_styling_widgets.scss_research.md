# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_styling_widgets.scss

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_styling_widgets.scss`
- Purpose: reusable styling primitives for node detail rendering.
- Important configuration: detail content wrapper, title/message/text styles, spacer, narrow input width, column-name pill, join condition row, SQL-expression block.
- Dependencies: shared CSS vars only.
- Integration role: common visual language for many node detail components and compact graph-node summaries.
- Risks: some join-condition styling overlaps with join-specific stylesheet definitions.
- Study notes: column names are rendered as monospace inline code-like chips.
