# Research: sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_tokenizer.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_tokenizer.h`
- Purpose: declares Gecko tokenizer and its helper APIs.
- Important symbols: `Callsite`, `ProcessPreprocessedFramesAndStacks`, `ProcessLegacyFramesAndStacks`, sample/marker processors, `InternFrame`, `pending_json_`, `trace_file_clock_`, mapping caches.
- Dependencies: chunked reader, sorter stream, storage/context, flat hash map for mapping dedup.
- Integration role: owns full-profile buffering and the callsite/mapping reconstruction path before handing events to the parser.
- Risks: `OnEventsFullyExtracted` is a no-op, so all completion work must happen in `OnPushDataToSorter`; tokenizer design assumes full JSON document availability by end-of-input.
