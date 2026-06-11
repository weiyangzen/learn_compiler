# Research: sources/perfetto/src/trace_processor/virtual_destructors.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_processor/virtual_destructors.cc`
- Purpose: out-of-line virtual destructor definition for `ChunkedTraceReader`.
- Important symbols: `ChunkedTraceReader::~ChunkedTraceReader()`.
- Dependencies: `chunked_trace_reader.h`.
- Integration role: provides a translation unit that anchors the vtable/destructor symbol for polymorphic deletion across the trace processor.
- Risks/study notes: minimal ABI-oriented file; behavior is entirely in the interface/derived classes.
