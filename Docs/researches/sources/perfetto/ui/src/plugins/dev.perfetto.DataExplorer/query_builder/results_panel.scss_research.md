# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/results_panel.scss

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/results_panel.scss`
- Purpose: styling for result-panel empty/error/loading states, query stats, and failing-SQL display.
- Important symbols/configuration: `.pf-results-panel-empty-state`, `.pf-query-stats`, `.pf-failing-sql` and nested BEM elements, warning-state modifier.
- Dependencies: CSS variables for text, border, surface, and warning colors; spinner and button class names from shared widgets.
- Integration role: gives the results panel a consistent centered empty state and a readable SQL error block with copy affordance support.
- Risks: none in logic; UX depends on shared variable definitions and widget class names remaining stable.
- Study notes: the empty state uses pseudo-elements to vertically center content when small while still allowing scrolling when content grows.
