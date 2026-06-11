# Research: sources/perfetto/src/trace_processor/importers/perf/reader.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/reader.h`
Purpose: provides a low-level sequential reader over `TraceBlobView` for POD fields, blobs, vectors, strings, and perf attrs. Important symbols: `Read`, `ReadPerfEventAttr`, `ReadBlob`, `ReadVector`, `ReadOptional`, `ReadCString`, `ReadStringView`, `Skip`, and `size_left()`. Dependencies/integration: this utility underpins almost every perf parser in this subset. Risks/study notes: it assumes `std::has_unique_object_representations_v<T>` for raw struct reads, performs native-endian memcpy-based decoding, and string readers have subtle cursor semantics (`ReadCString` stops at the null byte but does not advance past it).
