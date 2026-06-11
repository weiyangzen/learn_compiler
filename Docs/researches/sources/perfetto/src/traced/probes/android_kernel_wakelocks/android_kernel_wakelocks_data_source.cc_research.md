# Research: sources/perfetto/src/traced/probes/android_kernel_wakelocks/android_kernel_wakelocks_data_source.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_kernel_wakelocks/android_kernel_wakelocks_data_source.cc`
- Purpose: periodic probe that reads kernel/native wakelock totals, deduplicates by name, assigns stable ids, and emits delta time-held values.
- Important symbols/config: `DynamicLibLoader` lazily resolves `GetKernelWakelocks`; `WriteKernelWakelocks` handles incremental-state descriptors and delta packing; config defaults to 1000ms with 100ms minimum and a plausibility threshold of `10 * poll_interval_ms_`.
- Risk/study notes: zero, non-monotonic, and implausibly large totals are dropped with error flags; first observation starts from zero, so initial deltas can be large by design.
