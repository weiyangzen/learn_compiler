# Research: sources/perfetto/include/perfetto/protozero/static_buffer.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/protozero/static_buffer.h`
- Purpose: fixed-size `ScatteredStreamWriter` delegate and convenience wrappers for serializing into caller-owned or stack buffers.
- Key symbols: `StaticBufferDelegate`, `StaticBuffered<T>`, `StackBuffered<T, N>`, `Finalize()`.
- Dependencies/integration: uses `RootMessage` and `ScatteredStreamWriter`; intended for bounded-size serialization where expansion is forbidden.
- Risks/study notes: no growth support, so overruns become `CHECK` failures in implementation; `Finalize()` is the only supported way to learn encoded size; stack buffer bytes are intentionally left uninitialized until written.
