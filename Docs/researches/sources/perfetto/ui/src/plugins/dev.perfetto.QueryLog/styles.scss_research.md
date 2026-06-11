# Research: sources/perfetto/ui/src/plugins/dev.perfetto.QueryLog/styles.scss

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryLog/styles.scss`
- Purpose: layout and table styling for the query log, including compact metadata columns and expandable SQL body styling.
- Important selectors: `.pf-query-log-table`, `.pf-query-log-snippet`, `.pf-query-log-expanded > td`, `.pf-query-log-full`.
- Dependencies/integration: assumes the DOM structure from `query_log.ts`, especially six-column ordering and `pf-expanded` row class.
- Risks/study notes: comments do not match the TS column order exactly; styling relies on `nth-child()` column positions, so markup changes are brittle.
