# Research: sources/perfetto/src/trace_processor/metrics/sql/webview/BUILD.gn

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/webview/BUILD.gn`
- Purpose/config: defines the `webview` SQL source set.
- Important symbols: sources are `webview_jank_approximation.sql` and `webview_power_usage.sql`; guarded by SQLite enablement.
- Dependencies/integration: build manifest for WebView-specific metrics.
- Risks/study notes: only two metrics are included in this subset, both heuristic/approximate.
