# Research: sources/perfetto/src/android_internal/cpu_time_in_state.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/cpu_time_in_state.h`
Defines the small C ABI for CPU time-in-state export: `CpuTime { uid, cluster, total_time_ms }` and `GetCpuTimes`. Purpose is the same as other internal headers: keep Android internals out of higher-level callers. Study note: the ABI exposes only aggregated cluster totals, not per-frequency detail.
