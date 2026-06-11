# Research: sources/perfetto/src/trace_processor/importers/art_method/art_method_v2_tokenizer.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_v2_tokenizer.h`
Purpose: declares a `ChunkedTraceReader` implementation for ART method v2 traces, with explicit staged parsing hooks (`Parse`, `OnPushDataToSorter`, `OnEventsFullyExtracted`).

Important symbols/configuration:
- `ArtMethodV2Tokenizer` owns a `TraceSorter::Stream<ArtMethodEvent>` and a `util::TraceBlobViewReader`.
- `MethodInfo` stores interned method metadata: `name`, optional `pathname`, optional `line_number`.
- `ThreadInfo` tracks per-thread `comm`, whether it has been consumed, and a `method_stack`.
- Parse state flags: `header_parsed_`, `is_dual_clock_`, `trace_complete_`, `is_parsing_summary_`, plus timing fields `ts_`, `start_tsc_`, `tsc_frequency_`.

Dependencies/integration:
- Feeds `ArtMethodEvent` into the sorter, so this is tokenizer-stage logic rather than direct table writes.
- Uses `TraceProcessorContext`, `TraceStorage`, and string interning via `StringId`.
- `thread_map_`/`method_map_` indicate deferred resolution of thread/method metadata while parsing the stream.

Risks/study notes:
- Header/summary/body parsing is stateful and likely sensitive to chunk boundaries.
- Dual-clock support and TSC frequency fields imply timestamp normalization complexity.
- `method_stack` suggests enter/exit reconstruction; malformed nesting is an obvious correctness risk.
