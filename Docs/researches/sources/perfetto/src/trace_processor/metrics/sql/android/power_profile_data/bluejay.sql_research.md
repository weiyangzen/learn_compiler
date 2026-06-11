# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/bluejay.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/bluejay.sql`
Static `power_profile` data for device `bluejay`, with little/mid/big cluster frequency-power points for CPUs 0-7. Its role is configuration-only, feeding device-specific power joins elsewhere. Risk/study note: any cpufreq bin absent here will fail to join to a power estimate.
