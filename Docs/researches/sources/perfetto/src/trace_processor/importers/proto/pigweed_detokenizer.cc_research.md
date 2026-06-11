# Research: sources/perfetto/src/trace_processor/importers/proto/pigweed_detokenizer.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/pigweed_detokenizer.cc`
- Purpose: parses Pigweed token databases and detokenizes Pigweed binary log payloads into format strings plus typed numeric arguments.
- Key symbols: `CreateDetokenizer`, `CreateNullDetokenizer`, `PigweedDetokenizer::Detokenize`, `DetokenizedString::Format`, `FormatString` parser helpers (`SkipFlags`, `SkipAsteriskOrInteger`, `ReadLengthModifier`).
- Dependencies/integration: uses `protozero` varint/zigzag utilities, `base::StatusOr`, `FlatHashMap`, and `SprintfTrunc`.
- Risks/study notes: only live tokens (`date_removed == 0xFFFFFFFF`) are loaded; strings are unsupported as argument types; detokenization uses a fixed `32` byte formatting buffer and fails if a numeric expansion hits the truncation boundary; one bounds check relies on `memchr` result before null-check, so malformed string tables deserve scrutiny.
