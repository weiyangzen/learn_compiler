# Research: sources/perfetto/src/trace_processor/metrics/sql/android/process_unagg_mem_view.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/process_unagg_mem_view.sql`
Templated helper that converts an existing `{{table_name}}_by_oom_span` table into per-process repeated unaggregated samples. It emits `{{table_name}}_unagg_values`, packing `(ts, oom_score, value)` into `AndroidMemoryUnaggregatedMetric_Value`. Integration role is proto packaging for raw memory timelines; study note: it assumes the upstream span join already exists and is correctly named.
