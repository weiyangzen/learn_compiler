# Research: sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_tokenizer.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_tokenizer.h`
- Purpose: declares chunked tokenizer for perf text traces.
- Key state: buffered reader, mapping-name to dummy-mapping cache, and sorter stream of `PerfTextEvent`.
- Integration role: front door for text traces before sorter/parser stages.
- Study notes: `OnPushDataToSorter` is a no-op because tokenization pushes to sorter incrementally during `Parse`.
