# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_proxy_power.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_proxy_power.sql`
Maps CPU-frequency spans onto scheduled thread runtime to approximate per-thread power in mA, with example usage embedded in comments. It depends on `android/android_cpu_agg.sql`, `android/power_profile_data.sql`, trace `metadata` for build fingerprint parsing, `cpu_freq_view`, `power_profile`, `sched`, `thread`, and `SPAN_LEFT_JOIN`; outputs are `device`, `power_view`, `sched_real_threads`, and virtual table `power_per_thread`. Integration role is helper infrastructure for downstream ad hoc power-cost queries; risks/study notes: device parsing assumes a specific fingerprint slash layout, `power_view` requires exact frequency/device matches in the profile table, and idle pseudo-threads are dropped intentionally.
