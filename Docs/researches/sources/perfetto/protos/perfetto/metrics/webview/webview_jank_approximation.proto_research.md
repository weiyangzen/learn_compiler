# Research: sources/perfetto/protos/perfetto/metrics/webview/webview_jank_approximation.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/webview/webview_jank_approximation.proto`
Purpose: simple WebView jank-count metric. Key symbols: `WebViewJankApproximation` with counts for WebView janks, non-startup WebView janks, app janks, WebView total janks, and overall total janks. Dependencies/integration: surfaced through the WebView extension registry. Risks/study notes: the metric is count-only and “approximation” is part of the contract, so consumers should not assume strict frame-timeline accuracy.
