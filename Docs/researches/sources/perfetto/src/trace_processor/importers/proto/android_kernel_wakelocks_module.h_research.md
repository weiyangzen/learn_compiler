# Research: sources/perfetto/src/trace_processor/importers/proto/android_kernel_wakelocks_module.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_kernel_wakelocks_module.h`
- Purpose: declares Android kernel wakelock proto module.
- Key API: `ParseTracePacketData` and private `UpdateCounter`.
- State: interned string IDs for wakelock type labels.
- Study notes: header shows parsing is one-stage here; no custom tokenization path is needed.
