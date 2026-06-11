# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_panel.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_panel.ts`
- Purpose: node-inspector panel handling info/modify/result views plus automatic query analysis/execution orchestration through a shared service.
- Important symbols: `NodePanelAttrs`; `SelectedView`; `updateQuery`; button/section render helpers; `renderModifyView`; `renderContent`; component state fields like `prevSqString`, `currentQuery`, `resultTabMode`.
- Dependencies: Mithril, `AsyncLimiter`, `QueryNode`/`Query`, `isAQuery`, concrete node types (`SqlSourceNode`, `AggregationNode`), `NodeIssues`, UI widgets, `QueryExecutionService`.
- Integration role: this is the control surface for a selected node: it wires node UI edits to execution, displays generated SQL/proto, and injects view-layer actions like ungrouping.
- Risks: state is split between local `currentQuery` and `attrs.query` as “single source of truth”; fallback behavior may hide sync mistakes. `updateQuery` uses `JSON.stringify(sq.toJSON())` for change detection, which can be expensive or order-sensitive. Query processing is async and retried through `AsyncLimiter`; race handling depends heavily on `QueryExecutionService`.
- Study notes: nodes without structured queries are treated as valid no-ops if `validate()` passes; invalid/no-query nodes generate a canned diagnostic about missing multi-source inputs or invalid predecessors.
