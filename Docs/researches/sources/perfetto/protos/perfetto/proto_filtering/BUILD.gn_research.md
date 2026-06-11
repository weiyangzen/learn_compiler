# Research: sources/perfetto/protos/perfetto/proto_filtering/BUILD.gn

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/proto_filtering/BUILD.gn`
Purpose: build target for proto-filtering field-option support. Key symbols/config: `perfetto_proto_library("@TYPE@")`, source `proto_filter_options.proto`, deps on `../common:semantic_type_@TYPE@`, `import_dirs` for protobuf source roots, and generators `zero` plus `lite`. Dependencies/integration: prepares both lightweight and zero-copy code paths for filtering metadata consumers. Risks/study notes: unlike many metrics targets, this one is tied to protobuf options infrastructure, so generator/runtime compatibility matters more than descriptor aggregation.
