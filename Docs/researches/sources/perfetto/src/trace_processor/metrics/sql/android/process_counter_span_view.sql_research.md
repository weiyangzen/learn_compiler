# Research: sources/perfetto/src/trace_processor/metrics/sql/android/process_counter_span_view.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/process_counter_span_view.sql`
Templated helper that converts per-process counters into spans, extending the last sample to either process `end_ts` or `trace_end()`. It emits `{{table_name}}_span(ts,dur,upid,{{table_name}}_val)` from `counter` joined to `process_counter_track`; configuration comes from `{{table_name}}` and `{{counter_name}}`. Integration role is reusable process-scoped counter normalization; study note: it explicitly filters to `upid IS NOT NULL`.
