# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/input.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/input.sql`
Purpose: builds a normalized Chrome input-pipeline model, fills missing input types, detects coalescing, maps touch moves to scroll updates, and correlates Android input ids to touch moves. Important symbols: `_chrome_input_pipeline_steps_no_input_type`, `chrome_inputs`, `chrome_input_pipeline_steps`, `chrome_coalesced_inputs`, `chrome_touch_move_to_scroll_update`, and `chrome_dispatch_android_input_event_to_touch_move`. Dependencies: modules `chrome.android_input`, `intervals.intersect`, `slices.with_context`; tables `thread_slice`, `slice`, `args`; interval intersection macro `_interval_intersect!`. Integration role: core join layer between LatencyInfo steps, Android input delivery, and scroll update generation. Risks/study notes: duplicate-step suppression uses “last event wins”; touch-move mapping depends on slice containment heuristics and can fall back to a weaker ancestor relation; step-name string constants are critical.
