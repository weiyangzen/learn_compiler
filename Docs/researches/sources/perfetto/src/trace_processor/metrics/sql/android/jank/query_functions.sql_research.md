# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/query_functions.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/query_functions.sql`
Wraps the templated query generator in two SQL functions: `android_jank_correlate_frame_slice_impl` and a defaulted `android_jank_correlate_frame_slice`. It depends on `RUN_METRIC` side effects plus the table-set lookup functions from `query_base.sql`, and returns a human-readable string indicating the generated table names. Integration role is user-facing convenience for ad hoc CUJ/frame analysis; study note: the returned string is informational, while the real output is the created tables/views.
