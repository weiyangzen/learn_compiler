# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/redfin.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/redfin.sql`
Static `power_profile` rows for `redfin`, with CPUs 0-5 in cluster 0, CPU 6 in cluster 1, and CPU 7 in cluster 2. It feeds proxy-power and CPU-info calculations after device matching. Study note: exact frequency coverage matters because `JOIN power_profile` is equality-based.
