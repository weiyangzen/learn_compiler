# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_scroll_jank_v3.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_scroll_jank_v3.sql`
- Purpose: formats the newer scroll-jank analysis into per-scroll and whole-trace proto summaries.
- Important symbols: import `chrome.scroll_jank.scroll_jank_v3`; `chrome_scroll_jank_v3_causes_per_scroll`, `chrome_scroll_jank_v3_intermediate`, `chrome_scroll_jank_v3_output`.
- Dependencies/integration: consumes upstream views such as `chrome_janky_frames`, `chrome_frames_per_scroll`, and `chrome_frame_info_with_delay`.
- Risks/study notes: delay is normalized by `vsync_interval`; visible file is mainly aggregation/packaging, so core jank-cause logic lives in the imported module.
