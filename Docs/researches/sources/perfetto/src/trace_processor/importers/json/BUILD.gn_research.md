# Research: sources/perfetto/src/trace_processor/importers/json/BUILD.gn

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/json/BUILD.gn`
- Purpose: build rules for legacy JSON trace importer and tokenizer tests.
- Important symbols/configuration: `source_set("json")` and `perfetto_unittest_source_set("unittests")`.
- Dependencies: storage/sorter/tables/types/common utilities, V8 profile parser, systrace importer pieces, JSON arg/parser helpers.
- Integration role: packages Chrome/legacy JSON trace ingestion path and associated tokenizer tests.
- Risks: parser/tokenizer share many transitive dependencies, reflecting broad legacy-format surface area.
