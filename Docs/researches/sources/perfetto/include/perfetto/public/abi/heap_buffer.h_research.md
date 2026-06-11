# Research: sources/perfetto/include/perfetto/public/abi/heap_buffer.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/heap_buffer.h`
- Purpose: ABI-stable heap buffer object for protobuf serialization through `PerfettoStreamWriter`.
- Key symbols: opaque `PerfettoHeapBuffer`; `Create`, `CopyInto`, `Destroy`.
- Dependencies/integration: wraps stream-writer ABI for C callers; used by `public/data_source.h` when building serialized descriptors.
- Risks/study notes: lifetime couples the heap buffer and the caller-owned `PerfettoStreamWriter`; header does not expose size query, so callers must track written bytes separately.
