# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank_v4.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank_v4.sql`
Purpose: defines Chrome ScrollJankV4 analysis tables. `_chrome_scroll_jank_v4_sub_slice` normalizes sub-slice lookup across trace formats, `chrome_scroll_jank_v4_results` exposes frame-level metric outputs, and `chrome_scroll_jank_v4_reasons` expands repeated per-reason args.

Important symbols/configuration: `_chrome_scroll_jank_v4_sub_slice` switches between `result_id`-based joins and `descendant_slice(main_slice.id)` fallback via `has_result_id`; `chrome_scroll_jank_v4_results` extracts many `scroll_jank_v4.*` args from `slice.arg_set_id`; `first_event_latency_id` is derived from `first_scroll_update_type`; presentation/begin-frame timestamps come from named sub-slices. `chrome_scroll_jank_v4_reasons` parses indexed arg keys via glob/substring prefix extraction.

Dependencies: core `slice`, `args`, `descendant_slice`, `extract_arg`; joins conceptually to `chrome_event_latencies` through exposed event-latency IDs.

Integration role: this is a compatibility layer over evolving Chrome trace schemas, intended to give downstream metrics one stable table for ScrollJankV4 frames and another for jank reasons.

Risks/study notes: fallback descendant matching is explicitly weaker and misses some final instant sub-slices; the `GROUP BY id` + bare `dur` relies on SQLite’s documented “bare column from min row” behavior; several comments note older Chrome versions produce wrong/null `begin_frame_ts` or `presentation_ts`, so consumers need version-awareness.
