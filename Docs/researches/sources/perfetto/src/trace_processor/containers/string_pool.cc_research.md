# Research: sources/perfetto/src/trace_processor/containers/string_pool.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/containers/string_pool.cc`
- Implements block-based append-only string interning storage, with a separate large-string path.
- Important symbols: constructor null-slot initialization, `InsertString`, `InsertLargeString`, `InsertInCurrentBlock`.
- Dependencies: `StringPool` header, logging, `StringView`, compiler hints.
- Integration role: backing storage for canonical string IDs used throughout trace processor.
- Risks/study notes: hard fatal when unique small-string storage exceeds the fixed block budget; `InsertString` relies on append-only block semantics for lock-free small-string reads.
