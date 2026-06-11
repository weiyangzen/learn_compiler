# Research: sources/perfetto/src/trace_processor/importers/proto/BUILD.gn

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/BUILD.gn`
- Purpose: central GN build graph for proto importer modules, split into `minimal`, `full`, module base APIs, generated descriptor helpers, and unittests.
- Key configuration: `minimal` includes core packet/tokenizer/profile/track-event infrastructure; `full` layers Android/system/V8/graphics/etc.; several `perfetto_cc_proto_descriptor` targets embed descriptor sets; `proto_importer_module` and `packet_sequence_state_generation_hdr` provide shared module API/state.
- Dependencies: extensive protozero/protobuf targets, storage/sorter/util/common importers, gzip/json helpers, and optional ETW/ftrace/full subsystems.
- Risks/study notes: build layering matters; modules in `full` assume `minimal`; descriptor embedding is crucial for content analysis and dynamic proto parsing.
