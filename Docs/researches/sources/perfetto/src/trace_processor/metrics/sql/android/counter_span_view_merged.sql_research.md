# Research: sources/perfetto/src/trace_processor/metrics/sql/android/counter_span_view_merged.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/counter_span_view_merged.sql`
Creates a merged span view for a named counter, intentionally ignoring whether the counter came from a global or process-specific track and coalescing temporally adjacent identical values. The templated output `{{table_name}}_span` depends on `counter`, `counter_track`, `LAG`, `LEAD(trace_end())`, and caller-supplied `{{counter_name}}`. Integration role is helper normalization for downstream span statistics; risks/study notes: it discards track/process identity and assumes name alone is enough.
