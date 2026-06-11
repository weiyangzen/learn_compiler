# Research: sources/perfetto/src/trace_processor/importers/proto/android_kernel_wakelocks_state.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_kernel_wakelocks_state.h`
- Purpose: declares per-sequence state for kernel wakelock import.
- Key structures: `Metadata` (`name`, `type`) keyed by wakelock ID and `LastValue` keyed by wakelock name.
- Integration role: supports incremental decoding where IDs and delta values may arrive across packets.
- Risks/study notes: name-keyed `wakelock_last_values` means different IDs reusing the same name collapse onto one time series.
