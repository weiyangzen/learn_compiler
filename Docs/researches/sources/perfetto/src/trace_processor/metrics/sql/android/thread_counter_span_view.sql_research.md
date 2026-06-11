# Research: sources/perfetto/src/trace_processor/metrics/sql/android/thread_counter_span_view.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/thread_counter_span_view.sql`
- Purpose: template for building a span view from thread counter samples, turning point samples into `[ts, dur)` intervals.
- Important symbols/config: placeholders `{{table_name}}` and `{{counter_name}}`; `LEAD(ts, 1, thread.end_ts or trace_end()+1) - ts AS dur`; output value column named `{{table_name}}_val`.
- Dependencies/integration: joins `counter` to `thread_counter_track` and `thread`; meant to be expanded by code generation or metric templating.
- Risks/study notes: this is not executable as-is; duration end default uses `+1`, so final span semantics are subtly inclusive/exclusive-aware.
