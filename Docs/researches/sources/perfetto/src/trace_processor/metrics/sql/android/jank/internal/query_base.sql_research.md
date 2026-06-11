# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/internal/query_base.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/internal/query_base.sql`
Defines named CUJ table sets and helper functions that return the slice/frame/boundary table names for those sets, then exposes a slice-overlap predicate. Important objects are `android_jank_cuj_table_set`, the four lookup functions, and `android_jank_cuj_slice_overlaps`. Integration role is shared indirection for query-generation helpers; risk/study note: `android_jank_cuj_slice_overlaps` references `$ts_dur`, which is not one of its declared parameters and looks like a typo/bug in the fallback overlap clause.
