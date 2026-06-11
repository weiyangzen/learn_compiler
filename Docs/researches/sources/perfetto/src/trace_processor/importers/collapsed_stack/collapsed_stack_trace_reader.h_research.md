# Research: sources/perfetto/src/trace_processor/importers/collapsed_stack/collapsed_stack_trace_reader.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/collapsed_stack/collapsed_stack_trace_reader.h`
Purpose: header for a simple chunked reader for collapsed stack format.

Important symbols/configuration:
- Inherits `ChunkedTraceReader`.
- Stores `TraceProcessorContext*`, `TraceBlobViewReader`, a `DummyMemoryMapping*`, and optional aggregate profile id.
- Comment documents accepted syntax: semicolon-separated frames plus trailing sample count, `#` for comments.

Dependencies/integration:
- Includes `virtual_memory_mapping.h` and generated profiler table headers, matching the `.cc` path from text input to profile tables.

Risks/study notes:
- `OnEventsFullyExtracted` is a no-op, confirming this reader bypasses sorter-based deferred extraction.
- Reader is line-oriented; partial UTF-8/byte chunks are tolerated only insofar as lines are buffered intact.
