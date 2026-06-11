# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/shusky.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/shusky.sql`
This fragment is broader than its filename suggests: it inserts `power_profile` data for both `shiba` and `husky`, including 9 CPUs (0-8) and clusters 0/1/2. Integration is still static configuration, but this file extends coverage to newer devices with an extra high-performance CPU. Study note: the filename-to-device-name mismatch is important when tracing how a build fingerprint should match loaded profiles.
