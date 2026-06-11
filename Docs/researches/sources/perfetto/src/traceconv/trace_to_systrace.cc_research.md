# Research: sources/perfetto/src/traceconv/trace_to_systrace.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_systrace.cc`
- Purpose: emits classic systrace/ctrace output and also provides the shared `ExtractSystrace` path reused by JSON conversion.
- Important symbols: `QueryWriter` batches SQL result formatting; `ExtractRawEvents` dumps `to_ftrace(id)` rows with optional truncation; `FormatProcess`/`FormatThread` synthesize process/thread dumps when JSON-wrapped.
- Risk/study notes: manual JSON escaping and hardcoded legacy headers/clock-sync markers are compatibility-sensitive; truncation is size-estimated and discards either start or end of raw ftrace events.
