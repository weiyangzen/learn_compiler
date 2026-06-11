# Research: sources/perfetto/src/tracing/traced_proto_unittest.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/traced_proto_unittest.cc`
Unit tests for `TracedProto` field-writing helpers over scalar, repeated, nested, pointer, and `unique_ptr` inputs, plus custom `TraceFormatTraits`. It validates that wrapper APIs (`Set`, `AppendValue`, `AppendFrom`, `WriteTracedProtoField`) serialize to the expected generated protobufs and interoperate with debug annotations.
