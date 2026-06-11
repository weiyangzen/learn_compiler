# Research: sources/perfetto/ui/src/plugins/dev.perfetto.MetricsPage/metrics_page.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.MetricsPage/metrics_page.ts`
Purpose: interactive metrics workbench for legacy metric v1 execution and newer metric-v2 trace summaries, including JSON/table rendering. Important symbols are `MetricsV1Controller`, `MetricV2Fetcher`, `MetricsPage`, helpers `getMetrics`, `getMetricV1`, `getMetricV2`, and `parseTraceSummary()`, plus the embedded example prototexts. Dependencies: engine/trace APIs, protobuf decoders (`TraceSummary`, metric row/value schemas), many widgets (`Editor`, `Tabs`, `DataGrid`, `RadioGroup`, etc.), and result helpers. Integration role: queries trace metrics table, runs `engine.computeMetric()` for v1, or `engine.summarizeTrace(..., 'proto')` for v2, then decodes bundles into tabular schemas keyed by metric id. Risks/study notes: v2 table parsing infers schema mostly from the first spec and `value` fields, so more complex summaries/templates could expose schema edge cases. The `Editor` callback note is important: current attrs are cached because the editor keeps old callbacks.
