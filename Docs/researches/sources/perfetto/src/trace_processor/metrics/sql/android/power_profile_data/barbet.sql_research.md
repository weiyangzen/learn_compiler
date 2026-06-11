# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/barbet.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/barbet.sql`
Static DVFS power-profile dataset for device `barbet`, inserting per-CPU `(cluster,freq,power)` rows into `power_profile`. Integration is indirect via `power_profile_data.sql` consumers such as CPU-info and proxy-power metrics. Study note: the file encodes topology explicitly (CPUs 0-5 cluster 0, CPU 6 cluster 1, CPU 7 cluster 2), so joins require exact device/frequency matches.
