# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/crosshatch.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/crosshatch.sql`
Static `power_profile` rows for `crosshatch`, structurally similar to `blueline` with CPUs 0-3 in cluster 0 and 4-7 in cluster 1. It only contributes lookup data for later joins. Study note: since it is plain `INSERT OR REPLACE`, later loads could overwrite duplicate keys if present.
