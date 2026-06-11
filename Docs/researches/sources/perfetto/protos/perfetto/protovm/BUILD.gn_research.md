# Research: sources/perfetto/protos/perfetto/protovm/BUILD.gn

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/protovm/BUILD.gn`
Purpose: build definitions for ProtoVM program and compiler-config descriptors. Key symbols/config: one `perfetto_proto_library("@TYPE@")` for `vm_program.proto` with `vm_program.descriptor`, and one `perfetto_proto_library("compile_config_@TYPE@")` for `compile_config.proto` with its own descriptor. Dependencies/integration: descriptor generation suggests offline compilation/introspection workflows. Risks/study notes: split targets imply runtime program format and compiler configuration are versioned separately; only the compile-config source is visible here.
