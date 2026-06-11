# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/timerange_source.scss

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/timerange_source.scss`
- Purpose: styling for the time-range source editor and info display.
- Important selectors: `.pf-timerange-mode-row`, `.pf-timerange-list`, `.pf-timerange-info-mode`, `.pf-node-info-empty`, plus section-title/value-display styles.
- Dependencies: theme CSS vars, including fallbacks to app-color tokens.
- Integration role: makes dynamic/static mode controls and readouts visually distinct from generic node editors.
- Risks: several comments imply richer design intent than the TypeScript currently consumes; unused selectors may accumulate if UI structure changes.
- Study notes: the larger scaled switch in `.pf-timerange-mode-row` suggests this node emphasizes mode selection as the primary affordance.
