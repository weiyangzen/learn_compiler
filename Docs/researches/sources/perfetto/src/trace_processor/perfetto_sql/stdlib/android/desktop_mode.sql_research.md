# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/desktop_mode.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/desktop_mode.sql`
Purpose: reconstructs desktop-mode window lifetimes from statsd atoms. Important symbols: `android_desktop_mode_windows`, atoms CTE pipeline (`dw_statsd_events_add/remove/update_by_instance/reset_event`). Deps: `android.statsd`, `android_statsd_atoms`, `extract_arg`, `trace_start/end`. Integration role: event-to-interval normalization for desktop window sessions. Risks/study notes: fallback rules are heuristic for missing add/remove events, and FULL JOIN plus update-only fallback may produce approximate lifetimes around resets.
