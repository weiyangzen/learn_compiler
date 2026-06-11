# Research: sources/perfetto/src/tools/ftrace_proto_gen/ftrace_proto_gen.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/ftrace_proto_gen/ftrace_proto_gen.cc`
Purpose: shared generator logic for ftrace event proto names, allowlist parsing, field inference, `FtraceEvent` proto emission, and `event_info.cc` string generation. Important symbols are `EventNameToProtoFieldName`, `EventNameToProtoName`, `ReadAllowList`, `ToProtoFields`, `GenerateFtraceEventProto`, `SingleEventInfo`, `GenerateEventInfo`, and `ProtoHeader`; integration role is schema/code generation from kernel format descriptions plus existing descriptors; risks/study notes: event ids `327` and `542` are hard-coded skips, several field names/types are explicitly filtered, and inferred types are heuristic.
