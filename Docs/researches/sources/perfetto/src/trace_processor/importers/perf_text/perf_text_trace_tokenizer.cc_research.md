# Research: sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_tokenizer.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_tokenizer.cc`
- Purpose: chunked reader for text-based perf stack dumps; parses sample blocks, interns dummy mappings/frames, builds callsites, and pushes `PerfTextEvent`s into sorter time order.
- Key symbols: buffered newline iteration via `TraceBlobViewReader`; frame parsing expects `symbol ... (mapping)` lines; per-mapping `DummyMemoryMapping` cache; timestamp conversion uses monotonic machine clock.
- Dependencies/integration: uses sample-line parser, `MappingTracker`, `StackProfileTracker`, `ClockTracker`, storage interned strings, and stats.
- Risks/study notes: any malformed sample header or frame line returns error immediately; unresolved/absent frames drop sample with a stat; frames are based on dummy mappings and symbol strings only, so no real address provenance exists.
