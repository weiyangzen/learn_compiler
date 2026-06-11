# Research: sources/perfetto/src/trace_processor/util/proto_profiler.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/proto_profiler.cc`
Purpose: walks a protobuf message using runtime descriptors and yields per-field size samples for profiling where bytes are spent. Important symbols are `SizeProfileComputer`, helper `GetFieldTypeName`, `GetLeafTypeName`, `Reset`, `GetNext`, and `GetFieldSize`; nested messages recurse by pushing decoder/descriptor state, unknown fields accumulate into an `unknown` bucket, and residual bytes become per-message “overhead”. Dependencies are `DescriptorPool`, `protozero::ProtoDecoder/Field`, and descriptor enums; integration role is analysis tooling over arbitrary proto payloads once descriptors are loaded. Risks/study notes: field validity failure stops iteration early, unknown handling is aggregate rather than per-tag, and message-type resolution failure aborts further profiling.
