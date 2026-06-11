# Research: sources/perfetto/src/trace_processor/metrics/sql/webview/webview_power_usage.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/webview/webview_power_usage.sql`
- Purpose: approximates WebView-related power use by attributing `power_per_thread` to browser-like slices, renderer processes, host apps, and WebView-only thread subsets.
- Important symbols: runs `android/android_proxy_power.sql` and `android/cpu_info.sql`; key tables include `top_level_slice`, `webview_browser_slices`, `webview_renderer_threads`, `host_app_threads`, `webview_only_threads`, plus per-core summary/output tables.
- Dependencies/integration: relies on `chrome.host_app_package_name` process args and `core_type_per_cpu`; produces reusable summary tables rather than a final proto.
- Risks/study notes: this is explicitly approximate because WebView shares host-app processes/threads; thread-name allowlists for `webview_only_threads` are heuristic and easy to go stale.
