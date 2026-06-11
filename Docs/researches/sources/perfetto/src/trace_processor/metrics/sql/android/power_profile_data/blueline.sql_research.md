# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/blueline.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/blueline.sql`
Static `power_profile` inserts for `blueline`, mapping CPUs 0-3 to cluster 0 and CPUs 4-7 to cluster 1 with many frequency bins. Integration is the shared power-profile lookup path. Study note: this dataset is highly granular on big-cluster frequencies compared with some other devices.
