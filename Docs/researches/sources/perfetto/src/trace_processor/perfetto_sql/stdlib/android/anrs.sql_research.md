# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/anrs.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/anrs.sql`
Purpose: derives ANR classification helpers and a normalized `android_anrs` table from counters, slices, and process metadata. Important symbols: helper functions `_extract_anr_type`, `_get_broadcast_flag`, `_default_anr_dur`, `_extract_anr_duration_from_subject`, `_platform_to_standard_anr_type`, `_get_intent`, `_get_component`; final table `android_anrs`. Deps: base tables like `process_counter_track`, `counter`, `slice`, `process`, plus macros/functions such as `cast_int!`, `str_split`, `unhex`, `regexp_extract`; integration role is a high-level Android incident model for ANR investigations. Risks/study notes: logic is string-pattern heavy and OEM/format sensitive, timer matching is heuristic (`closest matching timer`), and comments explicitly call some mappings temporary.
