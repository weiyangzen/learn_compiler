# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/cujs.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/cujs.sql`
This file is a thin adapter that only includes `android.cujs.base` to expose the `android_jank_cuj` base table. Integration role is namespace normalization for callers expecting this path. Study note: there is no local transformation logic here.
