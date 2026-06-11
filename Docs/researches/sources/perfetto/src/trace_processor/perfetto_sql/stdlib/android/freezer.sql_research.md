# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/freezer.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/freezer.sql`
Purpose: parses freeze/unfreeze slices into intervalized process freezer events and provides pid/upid/reason helpers. Important symbols: `_extract_freezer_pid`, `_pid_to_upid`, `_translate_unfreeze_reason`, `android_freezer_events`. Deps: `slice`, `process`, `trace_start/end`. Integration role: reusable process-freezer normalization, also imported by broadcast logic for pid-to-upid resolution. Risks/study notes: pid resolution is best effort and explicitly imperfect when lifecycle metadata is missing; unfreeze reason mapping is partial.
