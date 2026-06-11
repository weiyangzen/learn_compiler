# Research: sources/perfetto/src/trace_processor/importers/proto/profile_packet_utils.h

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/profile_packet_utils.h`
- Purpose: inline helpers for converting profiling proto decoders into internal source structs and stringifying profiling enums.
- Key symbols: `MakeSourceMapping`, `MakeSourceFrame`, `MakeSourceCallstack`, `StringifyCpuMode`, `StringifyStackUnwindError`, plus declaration of `MakeMappingName`.
- Dependencies/integration: shared utility layer between parser/module code and `ProfilePacketSequenceState`; converts pbzero decoder fields directly into internal structs without validation.
- Risks/study notes: enum stringifiers default to `"unknown"` if an unhandled serialized value appears; conversion helpers preserve proto IDs verbatim, so downstream validation remains essential.
