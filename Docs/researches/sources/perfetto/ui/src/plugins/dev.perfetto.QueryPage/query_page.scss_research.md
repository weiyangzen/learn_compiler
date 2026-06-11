# Research: sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/query_page.scss

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/query_page.scss`
- Purpose: primary layout styling for the query page, editor/results split, sidebar tabs, query history, and table list/details UI.
- Important selectors: `.pf-query-page__editor-tabs`, `__editor-panel`, `__results-panel`, `__history`, `.pf-simple-table-list*`.
- Dependencies/integration: matches the BEM-style class names used by `query_page.ts` and `table_list.ts`; also styles hover-only copy/query controls.
- Risks/study notes: several height calculations assume fixed tab bar geometry; table-list hover visibility is CSS-driven, so DOM/class changes affect discoverability.
