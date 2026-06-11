# Research: sources/perfetto/src/trace_processor/metrics/sql/android/global_counter_span_view.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/global_counter_span_view.sql`
Creates a span view for a global counter track with no dimensions other than name, using `_counter_track_is_only_name_dimension` from `counters.global_tracks`. The templated output `{{table_name}}_span` emits `ts`, `dur`, and `{{table_name}}_val` from `counter`/`counter_track`. Integration role is a stricter alternative to merged counter-span helpers; study note: it will intentionally ignore tracks with extra dimensions.
