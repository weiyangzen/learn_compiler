# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/table_list.scss

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/table_list.scss`
- Purpose: styles the table-selection modal, search/filter controls, table cards, selected/disabled states, and rendered descriptions.
- Important symbols/configuration: `.pf-table-selection-modal`, `.pf-exp-node-panel-help`, `.pf-tag-filter`, `.pf-search-and-filter`, `.pf-selected-table`, `.pf-disabled-module`, `.table-description`.
- Dependencies: shared card/widget layers, CSS variables such as `--surface`, `--primary`, `--rgb-error`, and browser support for `:has()` and `@layer`.
- Integration role: provides the visual structure for the searchable SQL table picker and its filter chips/switches.
- Risks: `:has()` can be a browser-compatibility dependency; description styling assumes markdown-rendered HTML structure.
- Study notes: selected cards are accent-highlighted via `@layer pf-widgets` overrides; disabled modules are visually dimmed rather than removed unless the TS component filters them out.
