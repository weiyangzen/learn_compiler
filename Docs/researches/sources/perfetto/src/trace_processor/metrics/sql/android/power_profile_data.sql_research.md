# Research: sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/power_profile_data.sql`
Defines the shared `power_profile(device,cpu,cluster,freq,power)` table and populates it by running device-specific SQL fragments. This is central static configuration consumed by `cpu_info.sql`, `android_proxy_power.sql`, and any metric joining observed `cpufreq` values to power. Study note: exact device/frequency coverage is only as complete as the listed imports; in the visible subset, `sailfish.sql` exists but is not loaded here.
