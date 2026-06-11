# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/tests_scroll_jank.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/tests_scroll_jank.py`
Purpose: validates the `chrome_scroll_jank_v3` metric on a real trace. Important symbols: `ChromeScrollJankMetrics.test_chrome_scroll_jank_v3`, `Metric('chrome_scroll_jank_v3')`, expected proto fields like `trace_num_frames`, `trace_num_janky_frames`, per-scroll `scroll_jank_causes`, and `vsync_interval_ms`. Dependencies/integration: pure harness wrapper over a `DataPath` trace, asserting serialized metric proto shape/content. Risks/study notes: brittle to algorithm retuning and floating-point changes; useful as a golden for cause naming and per-scroll aggregation behavior.
