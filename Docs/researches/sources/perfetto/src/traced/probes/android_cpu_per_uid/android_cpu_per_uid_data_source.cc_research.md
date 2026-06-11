# Research: sources/perfetto/src/traced/probes/android_cpu_per_uid/android_cpu_per_uid_data_source.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_cpu_per_uid/android_cpu_per_uid_data_source.cc`
- Purpose: periodic poller that snapshots per-UID CPU time deltas and emits `cpu_per_uid_data`.
- Important symbols/config: `poll_ms` default 1000ms, min 10ms; `Start`, `Tick`, `WriteCpuPerUid`, `ClearIncrementalState`; packets use incremental-state sequence flags and set `cluster_count` only on first emission.
- Risk/study notes: `total_time_ms` is flattened across UIDs/clusters into one packed field, so readers must interpret it using `cluster_count`; baseline reset semantics are delegated to `AndroidCpuPerUidPoller`.
