# Research: sources/perfetto/src/android_internal/cpu_time_in_state.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/cpu_time_in_state.cc`
Bridges to `android::bpf::getUidsUpdatedCpuFreqTimes`. `GetCpuTimes` flattens returned `uid -> cluster -> freq bucket` data into `CpuTime` rows, summing per-cluster nanoseconds into `total_time_ms`, and updates `last_update_ns` through the underlying API. It truncates on caller buffer exhaustion via `size_of_arr`. Risk: partial output is silent, and precision is reduced from ns to ms.
