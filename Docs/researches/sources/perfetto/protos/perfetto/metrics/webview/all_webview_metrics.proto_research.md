# Research: sources/perfetto/protos/perfetto/metrics/webview/all_webview_metrics.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/webview/all_webview_metrics.proto`
Purpose: registers WebView-specific metrics as `TraceMetrics` extensions. Key symbols: `extend TraceMetrics { optional WebViewJankApproximation webview_jank_approximation = 2001; }`. Dependencies/integration: imports `metrics.proto` plus `webview_jank_approximation.proto`; relies on the `TraceMetrics` WebView extension range `2001 to 2500`. Risks/study notes: single-extension file now, but future additions must preserve numbering discipline.
