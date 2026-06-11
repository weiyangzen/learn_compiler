# Research: sources/perfetto/src/traced/probes/common/android_cpu_per_uid_poller.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/common/android_cpu_per_uid_poller.h`
Declares the lightweight `CpuPerUidTime` value type and `AndroidCpuPerUidPoller` with `Start`, `Poll`, and `Clear`. Important internal state is `last_update_ns_`, the lazily initialized dynamic loader, and `previous_times_` in a `FlatHashMap<uint64_t, uint64_t>`. Study note: this is a reusable helper, not a data source; integration happens wherever a probe needs Android per-UID CPU deltas.
