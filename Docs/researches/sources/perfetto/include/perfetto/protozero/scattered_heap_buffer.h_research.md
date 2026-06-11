# Research: sources/perfetto/include/perfetto/protozero/scattered_heap_buffer.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/protozero/scattered_heap_buffer.h`
- Purpose: heap-backed implementation of `ScatteredStreamWriter::Delegate`, plus a one-object helper for serializing protozero messages into growable buffers.
- Key symbols: `ScatteredHeapBuffer::Slice` ownership/used-range accounting; buffer APIs `GetSlices`, `StitchSlices`, `StitchAsUniquePtr`, `GetRanges`, `Reset`; `HeapBuffered<T>` wrapper with `SerializeAs*` and `Reset`.
- Dependencies/integration: depends on `ScatteredStreamWriter`, `RootMessage`, and contiguous memory range semantics; suitable for tests/utilities/manual serialization.
- Risks/study notes: caller must set `writer_` on the buffer for accurate slice usage accounting; `SerializeAs*` finalizes the message before materialization; `Reset` keeps one cached slice, so memory is not fully released.
