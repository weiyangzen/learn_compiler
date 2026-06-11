# Research: sources/perfetto/src/tools/ftrace_proto_gen/ftrace_descriptor_gen.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/ftrace_proto_gen/ftrace_descriptor_gen.cc`
Purpose: code generator that turns a protobuf descriptor pool into a compact C++ ftrace descriptor table used by trace processing. Important logic finds `perfetto.protos.FtraceEvent`, walks its `oneof event`, computes max ids, and emits `FtraceMessageDescriptor` arrays plus lookup helpers; integration role is binary-tooling output generation; risks/study notes: nested message fields are intentionally skipped and name lookup in the generated API is linear.
