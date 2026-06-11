# Research: sources/perfetto/src/trace_processor/importers/perf/spe_record_parser.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/spe_record_parser.h`
- Purpose: declares `SpeRecordParserImpl` as sorted-record consumer for SPE records.
- Key structures: `CachedStringIdArray` memoizes enum-to-`StringId` internings; `InflightSpeRecord` stores only the parsed instruction address; `OperationName` normalizes operation classes to a smaller storage enum.
- State/dependencies: owns a `Reader`, current row/record state, cached string arrays, and optional dummy mapping.
- Study notes: design shows a two-level parser split: tokenizer delimits records, parser interprets packets and symbolization.
