# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_issues.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_issues.ts`
- Purpose: lightweight issue container for node validation/execution problems plus warnings.
- Important symbols: `NodeIssues` fields (`queryError`, `responseError`, `dataError`, `warnings`, `executionError`), `hasIssues`, `getTitle`, `clear`, `clearExecutionError`, `setValidationError`.
- Dependencies: plain TypeScript only.
- Integration role: shared error state consumed by node rendering (`NodeBox` warning icon/tooltips) and likely execution/validation flows.
- Risks: `getTitle` joins warnings via `Error` object stringification, so formatting depends on `Error.toString()`. Duplicate license line appears in header comment but has no runtime effect.
- Study notes: `executionError` intentionally persists across `clear()` so validation refreshes do not erase execution-failure context.
