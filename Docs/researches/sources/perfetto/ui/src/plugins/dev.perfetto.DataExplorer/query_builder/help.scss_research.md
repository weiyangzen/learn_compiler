# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/help.scss

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/help.scss`
- Purpose: styles the help/landing panel and searchable table list.
- Important configuration: sticky getting-started cards, hover elevation, scrollable table list, importance chip color coding, search input extension from `.pf-exp-input`.
- Dependencies: shared CSS vars and card/search classes.
- Integration role: visual shell for `DataExplorerHelp` and `TableList`.
- Risks: sticky header plus full-height scrolling requires surrounding layout to be well-bounded; otherwise overflow behavior can be awkward.
- Study notes: importance classes map semantic levels to theme colors rather than bespoke palette.
