# Research: sources/perfetto/src/trace_processor/importers/json/json_trace_tokenizer.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/json/json_trace_tokenizer.h`
- Purpose: declares JSON tokenizer, visible helper enums/functions, and parse-state machine.
- Important symbols: `ReadKeyRes`, `ReadSystemLineRes`, `ReadOneJsonKey`, `ReadOneSystemTraceLine`, `TraceFormat`, `TracePosition`, parser/sorter members, `buffer_`.
- Dependencies: chunked reader, clock tracker, legacy V8 tracker, parser types, parser/tokenizer utilities.
- Integration role: main incremental ingestion object for JSON traces.
- Risks: `OnPushDataToSorter` only validates final state; it does not flush additional parsing beyond what incremental `Parse` already did, so callers must supply complete data before finalization.
