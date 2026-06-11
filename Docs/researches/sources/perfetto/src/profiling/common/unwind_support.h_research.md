# Research: sources/perfetto/src/profiling/common/unwind_support.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/unwind_support.h`
- Purpose: declarations for unwinding support classes and metadata container.
- Important symbols: move-enabled `FDMaps`, `FDMemory`, `StackOverlayMemory`, `UnwindingMetadata`, and `StringifyLibUnwindstackError`.
- Dependencies/integration: directly exposes libunwindstack types and Android-only JIT/Dex helpers, making this header part of the profiler/unwinder boundary.
- Risks/study notes: `UnwindingMetadata` owns mutable state like `reparses` and `last_maps_reparse_time`; callers need to manage reparsing cadence externally.
