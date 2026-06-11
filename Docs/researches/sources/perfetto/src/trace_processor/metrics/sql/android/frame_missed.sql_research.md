# Research: sources/perfetto/src/trace_processor/metrics/sql/android/frame_missed.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/frame_missed.sql`
Templated helper for SurfaceFlinger-style missed-frame counters. It computes spans from successive counter timestamps on `process_counter_track` matching `{{track_name}}*`, extracts `display_id` from the counter name suffix, and writes templated `{{output}}` with `display_id`, `ts`, `dur`, and `value`. Study note: it intentionally does not partition `LAG` by track because it assumes only one matching track exists.
