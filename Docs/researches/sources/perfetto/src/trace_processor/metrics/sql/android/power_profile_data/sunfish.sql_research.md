# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/sunfish.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/sunfish.sql`
Static `power_profile` dataset for `sunfish`, mapping CPUs 0-5 to cluster 0 and CPUs 6-7 to cluster 1. It serves only as calibration data for downstream power joins. Study note: compared with many other fragments, this one has fewer frequency bins on big CPUs.
