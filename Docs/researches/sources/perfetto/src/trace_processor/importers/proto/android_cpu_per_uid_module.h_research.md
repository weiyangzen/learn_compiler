# Research: sources/perfetto/src/trace_processor/importers/proto/android_cpu_per_uid_module.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_cpu_per_uid_module.h`
- Purpose: declares module API and internal accumulation maps for Android CPU-per-UID import.
- Key state: global `last_value_`, `cumulative_`, and per-cluster app/system totals.
- Integration role: module-level state complements per-sequence state stored in `AndroidCpuPerUidState`.
- Study notes: split between sequence-local and global state is important for understanding incremental packet semantics.
