# Research: sources/perfetto/src/trace_processor/trace_processor.cc

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/trace_processor.cc`
Purpose: thin public API implementation for constructing and feeding a trace processor. Important symbols: `TraceProcessor::CreateInstance` returns `TraceProcessorImpl`, `TraceProcessor::~TraceProcessor`, and `TraceProcessor::Parse(std::unique_ptr<uint8_t[]>, size_t)` delegating to `TraceProcessorStorage::Parse`. Dependencies: `trace_processor_impl.h`, `trace_processor_storage.h`, and the public API header. Integration role: this is the bridge between the stable API surface and the concrete internal implementation. Risks/study notes: the file is intentionally minimal; parsing is funneled through `TraceProcessorStorage`, so behavior changes often live elsewhere.
