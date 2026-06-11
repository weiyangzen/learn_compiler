# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_jank_intervals.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_jank_intervals.sql`
Purpose: converts v3 janky frames into janky EventLatency rows, presentation intervals, per-scroll stats, and coalesced jank intervals. Important symbols: `chrome_janky_event_latencies_v3`, `chrome_janky_frame_presentation_intervals`, `chrome_scroll_stats`, and `chrome_scroll_jank_intervals_v3`; interval coalescing is done via `janky_latencies`, `ordered_jank_end_ts`, `range_starts`, and `range_groups`. Dependencies: `chrome.chrome_scrolls`, `chrome.scroll_jank.scroll_jank_v3`, and `chrome.event_latency`. Integration role: turns per-frame jank detections into interval-level artifacts and summary stats. Risks/study notes: all semantics are tied to v3 jank classification; frame-delay math assumes meaningful `delay_since_last_frame / vsync_interval`.
