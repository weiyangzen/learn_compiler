# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cujs/cuj_frame_counters.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cujs/cuj_frame_counters.sql`
Purpose: adds CUJ-specific missed-callback and counter extraction utilities. Important symbols: `_marker_missed_callback`, `_android_cuj_missed_vsyncs_for_callback`, `_android_jank_cuj_counter`, `_android_jank_cuj_counter_value`. Deps: `android.cujs.base`, process counter tracks, slice markers. Integration role: side-channel metric access for CUJ diagnostics and plugins. Risks/study notes: counter/marker lookup is timestamp-window based and returns first ordered match, so repeated updates inside a CUJ may be simplified.
