# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/oriole.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/oriole.sql`
Static `power_profile` dataset for `oriole`, with clusters 0/1/2 across CPUs 0-7. It exists purely to support later exact joins from build fingerprint and `cpufreq`. Study note: the frequency bins and values match the same general shape as `raven`/`bluejay`.
