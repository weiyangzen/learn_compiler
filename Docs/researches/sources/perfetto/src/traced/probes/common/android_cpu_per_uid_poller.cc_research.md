# Research: sources/perfetto/src/traced/probes/common/android_cpu_per_uid_poller.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/common/android_cpu_per_uid_poller.cc`
Implements a small polling adapter around dynamically loaded `android_internal::GetCpuTimes`, returning per-UID CPU-time deltas grouped by cluster. `Poll()` assumes returned rows are grouped by UID, infers cluster count from the first UID, keys historical totals as `(uid << 32) | cluster`, and emits only UID entries whose cluster deltas contain at least one nonzero value. Main risks are ABI/order assumptions: corrupted cluster indices are silently skipped, first-sample values are treated as deltas-from-zero, and `Start()` must be called before `Poll()` or `lib_` would be unset.
