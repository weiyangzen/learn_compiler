# Research: sources/perfetto/src/profiling/common/unwind_support.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/unwind_support.cc`
- Purpose: low-level libunwindstack adapters for reading target memory/maps and managing unwind metadata.
- Important symbols: `StackOverlayMemory`, `FDMemory`, `FDMaps`, `UnwindingMetadata`, and `StringifyLibUnwindstackError`. `FDMaps::Parse` marks non-ashmem `/dev/` mappings as device maps; Android-only methods lazily create JIT/Dex helpers.
- Dependencies/integration: bridges Perfetto file abstractions with libunwindstack’s `Memory`/`Maps` APIs; used by profiling daemons during remote unwinding.
- Risks/study notes: `StringifyLibUnwindstackError` lacks a default/fallback return, so new enum values would create undefined behavior unless compiler diagnostics catch it. `StackOverlayMemory` only serves reads fully contained in the overlay range.
