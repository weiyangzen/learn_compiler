# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/taimen.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/taimen.sql`
Static DVFS power-profile rows for `taimen`, with CPUs 0-3 in cluster 0 and 4-7 in cluster 1. Integration is configuration-only through `power_profile`. Study note: it has very dense big-cluster frequency coverage, which makes it useful for exact cpufreq joins if the trace uses the same bins.
