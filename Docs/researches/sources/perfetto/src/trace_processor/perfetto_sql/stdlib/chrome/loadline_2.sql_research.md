# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/loadline_2.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/loadline_2.sql`
Purpose: extracts page-stage timestamps for LoadLine2 user-timing scenarios and associated rendering milestones. Important symbols: function `_chrome_get_next_presentation_time_by_pid`; views/tables `_chrome_loadline2_marks_with_pid`, `_story_start`, `_story_pid`, `_start_request`, `_renderer_ready`, `_visual_*`, `_interactive_*`, and final `chrome_loadline2_stages`. Dependencies: `slices.with_context`, `slice`, `process_slice`, `thread_slice`, `ancestor_slice`, `thread_track`, `process_track`, `thread`, `process`; relies on `blink.user_timing` names of form `LoadLine2/<page>/<mark>`. Integration role: turns benchmark-like story markers into a single per-page stage table for latency analysis. Risks/study notes: joins are page-name based and assume one consistent renderer pid per page; presentation lookup depends on `PipelineReporter`/`frame_reporter` state naming.
