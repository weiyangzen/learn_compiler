# Research: sources/perfetto/src/trace_processor/metrics/sql/android/composition_layers.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/composition_layers.sql`
A templated helper that turns a layer-count counter track into timestamped `(display_id, value)` rows using `LAG(ts)` as segment start. Inputs are `counter` and `process_counter_track` filtered by `{{track_name}}*`; output is templated `{{output}}`. Integration role is shared display/composition preprocessing; risks/study notes: display parsing depends on parentheses in `name`, and the first sample is dropped because `ts IS NOT NULL` after `LAG`.
