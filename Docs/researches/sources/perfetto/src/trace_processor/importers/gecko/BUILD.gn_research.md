# Research: sources/perfetto/src/trace_processor/importers/gecko/BUILD.gn

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/gecko/BUILD.gn`
- Purpose: defines build targets for Gecko importer pieces.
- Important symbols/configuration: `source_set("gecko_event")` for shared event type header; `source_set("gecko")` for tokenizer/parser implementation.
- Dependencies: storage/tables/sorter/common importer utilities plus JSON helper targets.
- Integration role: keeps event type reusable while bundling parser/tokenizer as the actual importer unit.
- Risks: no test target is declared in this file, so importer validation likely lives elsewhere or is absent in this subset.
