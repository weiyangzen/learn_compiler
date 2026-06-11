# Research: sources/perfetto/include/perfetto/public/protos/BUILD.gn

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/protos/BUILD.gn`
- Purpose: GN target enumerating generated public `.pzc.h` protobuf definitions.
- Key symbols/config: `source_set("protos")` listing common/config/trace/track-event generated headers.
- Dependencies/integration: public headers depend on this target for schema-specific message/enum accessors.
- Risks/study notes: list establishes which generated schemas are part of the supported public surface in this subset.
