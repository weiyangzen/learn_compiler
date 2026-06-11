# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/webview/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/webview/tests.py`
Purpose: validates `webview_jank_approximation` on a real trace asset. Important symbols: expected proto fields `webview_janks`, `webview_janks_without_startup`, `webview_app_janks`, `webview_total_janks`, `total_janks`. Dependencies/integration: straightforward diff-test harness using `webview_jank.pb`. Risks/study notes: only high-level counts are visible here; field naming suggests app-vs-webview partitioning and startup exclusion.
