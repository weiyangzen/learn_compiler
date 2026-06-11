# Research: sources/perfetto/src/trace_processor/metrics/sql/webview/webview_jank_approximation.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/webview/webview_jank_approximation.sql`
- Purpose: approximates WebView-caused jank by intersecting WebView renderer activity with self-jank frame-timeline slices and separating startup-related cases.
- Important symbols: `webview_processes`, `system_processes`, `webview_browser_startup_slices`, `webview_renderer_slices`, `all_self_jank_slices`, several `SPAN_JOIN` tables, `webview_jank_approximation_summary`, final output proto.
- Dependencies/integration: uses `process`, `slice`, `sched_slice`, `actual_frame_timeline_slice`; aimed at known host-app and WebView process patterns.
- Risks/study notes: comments explicitly frame this as an approximation; app allowlists and renderer name globs are narrow and Android-specific.
