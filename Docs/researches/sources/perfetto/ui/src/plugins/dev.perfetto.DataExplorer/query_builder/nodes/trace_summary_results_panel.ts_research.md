# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/trace_summary_results_panel.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/trace_summary_results_panel.ts`
- Purpose: Mithril results panel that executes trace-summary specs against the trace engine, parses proto bundles, and renders results in one or more `DataGrid` tabs.
- Important symbols: parsing helpers `parseDimensionValue`, `parseValueNumber`, `extractDimensionNames`, `parseTraceSummaryProto`; execution-state union `idle/loading/error/done`; `computeSpecHash`; menu rendering with manual/auto execute; `execute()` calling `engine.summarizeTrace([summarySpec], ..., 'proto')`.
- Dependencies: Mithril, `protos`, `TraceSummaryNode`, `Trace`, `DetailsShell`, `Button`, `Spinner`, `Switch`, `Tabs`, `DataGrid`, query-tree embedding helpers, and result empty-state widgets.
- Integration role: runtime bridge from query-builder metric templates to rendered tabular results. It re-embeds upstream query trees per metric before execution, then splits each bundle into per-value-column tabs.
- Risks: `computeSpecHash` ignores some possible template fields such as dimension display metadata, so auto-execute invalidation may miss certain config changes; `parseValueNumber` only handles `doubleValue`, treating absent/non-double values as `null`; there is no cancellation path for long-running executions.
- Study notes: result tab identity comes from metric IDs derived from proto specs, and a bundle without specs falls back to `bundleId`/`unknown` conventions.
