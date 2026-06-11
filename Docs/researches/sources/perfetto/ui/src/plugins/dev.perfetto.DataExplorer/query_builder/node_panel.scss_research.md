# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_panel.scss

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_panel.scss`
- Purpose: styles the right-side node panel, including header, article body, SQL-source mode, aggregation editors, and structured modify-view button/section layout.
- Important configuration: full-height flex column, scrollable `article`, code styling, hidden `.collapsed` state, sticky bottom action bar, absolute top action overlay, section dividers, comment textarea styling.
- Dependencies: imports `./common.scss`; uses shared button/editor/input variables/classes.
- Integration role: layout substrate for `NodePanel`’s info/modify/result tabs.
- Risks: mixed absolute/sticky button regions may overlap content if section spacing is insufficient; SQL-source mode assumes embedded editor fills height.
- Study notes: section content uses `container-type: inline-size`, enabling local responsive rules in child components.
