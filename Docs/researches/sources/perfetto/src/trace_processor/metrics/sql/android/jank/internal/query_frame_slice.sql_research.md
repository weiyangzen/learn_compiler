# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/internal/query_frame_slice.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/internal/query_frame_slice.sql`
A templated CUJ query generator that trims arbitrary relevant slices to per-frame boundaries and emits both flat and aggregated views. Main outputs are `{{table_name_prefix}}_query_slice`, `{{table_name_prefix}}_slice_in_frame`, and `{{table_name_prefix}}_slice_in_frame_agg`; dependencies are caller-supplied table names and `android_jank_cuj_slice_overlaps`. Integration role is reusable frame-correlation machinery for manual jank investigations; study note: it expects the relevant slice table to share CUJ identifiers and IDs with one of the canonical CUJ slice tables.
