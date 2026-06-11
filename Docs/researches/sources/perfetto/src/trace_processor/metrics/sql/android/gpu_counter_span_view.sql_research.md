# Research: sources/perfetto/src/trace_processor/metrics/sql/android/gpu_counter_span_view.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/gpu_counter_span_view.sql`
A simple templated span view for GPU counter tracks. It joins `counter` to `gpu_counter_track`, partitions by `track_id`, emits `gpu_id`, and exposes the named value as `{{table_name}}_val`. Integration role is reusable GPU counter normalization; risk: rows with `gpu_id IS NULL` are dropped.
