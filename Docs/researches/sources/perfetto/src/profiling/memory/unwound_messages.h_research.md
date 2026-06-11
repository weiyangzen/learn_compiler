# Research: sources/perfetto/src/profiling/memory/unwound_messages.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/unwound_messages.h`
- Purpose: defines the post-unwind record types passed around inside heapprofd.
- Important symbols/config: `AllocRecord`, `FreeRecord`, `HeapNameRecord`.
- Dependencies/integration: combines `wire_protocol` payload structs with `unwindstack::FrameData` and build IDs; used between unwinding workers and trace-writing logic.
- Risks/study notes: structures are not marked ABI-stable here and are internal C++ transport objects, unlike the wire protocol structs.
