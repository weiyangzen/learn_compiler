# Research: sources/perfetto/src/trace_processor/importers/instruments/row_parser.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/instruments/row_parser.h`
- Purpose: declares row parser sorter sink.
- Important symbols: `Parse(int64_t, Row)`, `GetDummyMapping`, binary/dummy mapping caches.
- Dependencies: flat hash map, virtual memory mapping types, row/storage/context headers.
- Integration role: parser endpoint used by `InstrumentsXmlTokenizer`’s sorter stream.
- Risks: mapping caches key on importer-local ids and `UniquePid`; correctness depends on tokenizer dedup behavior.
