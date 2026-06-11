# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/event_latency.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/event_latency.sql`
Purpose: extracts and normalizes Chrome `EventLatency` slices and derives gesture-scroll-specific events with scroll ids. Important symbols: helper functions `_descendant_slice_begin`, `_descendant_slice_end`, `_has_descendant_slice_with_name`, `_get_presentation_timestamp`; tables `chrome_event_latencies` and `chrome_gesture_scroll_updates`. Dependencies: `slice`, `descendant_slice()`, `extract_arg`; presentation inference depends on descendant substage names like `*ToPresentation` and `LatchToSwapEnd`. Integration role: foundational event table for scroll, jank, and graphics-pipeline joins. Risks/study notes: descendant lookups are per-slice and potentially expensive; stage-name matching is string-based and tied to Chrome trace nomenclature; `scroll_id` is derived by cumulative counting of “first” updates, so it is trace-order dependent.
