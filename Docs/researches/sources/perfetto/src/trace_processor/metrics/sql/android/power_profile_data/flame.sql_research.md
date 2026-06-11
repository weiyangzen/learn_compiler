# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/flame.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data/flame.sql`
Static DVFS power-profile dataset for `flame`, using clusters 0/1/2 across CPUs 0-7. Integration is via `power_profile_data.sql` and exact device/frequency matching in consumers. Study note: it resembles `coral` in structure and is meant as static calibration data, not computed data.
