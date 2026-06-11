# Research: sources/perfetto/ui/src/plugins/dev.perfetto.QueryLog/query_log.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryLog/query_log.ts`
- Purpose: Mithril UI for a trace engine query log, with per-row expand/collapse and a paginated “show more” tab view.
- Important symbols: `formatMillis()`, `QueryLogRow` (renders status chip, query snippet/full text, copy button), `QueryTab` (`PAGE_SIZE = 100`, reverses `trace.engine.queryLog`, clear action via `trace.engine.clearQueryLog()`).
- Dependencies/integration: consumes `Trace`, `QueryLog`, `DetailsShell`, `Button`, `Chip`, `CopyToClipboardButton`; intended as a plugin-facing details panel over engine query execution history.
- Risks/study notes: `assertExists(ql.query)` makes missing query text fatal; row open state is component-local and can reset on remount/reorder; reverse+slice copies the whole log each render.
