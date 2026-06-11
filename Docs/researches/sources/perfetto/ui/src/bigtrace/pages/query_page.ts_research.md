# Research: sources/perfetto/ui/src/bigtrace/pages/query_page.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/pages/query_page.ts`
Owns the query workspace: tab strip, sidebar, history reopening, table browser, and initial example-query consumption. Core pieces are `QueryPage`, global `queryRightSidebarToggleFn`, `QueryTabsState`, `QueryRunner`, `QueryHistoryComponent`, and `sqlTablesLoader`; `view()` performs one-shot side effects for `queryState.initialQuery` and constructs `TabsTab[]` each redraw. Risks are lifecycle work inside render, UI state stored on the component instance, and many cross-module callbacks mutating shared tab objects.
