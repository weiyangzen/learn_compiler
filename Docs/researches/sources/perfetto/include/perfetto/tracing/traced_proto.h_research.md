# Research: sources/perfetto/include/perfetto/tracing/traced_proto.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/traced_proto.h`
- Purpose: typed wrapper around a protozero message plus optional `EventContext`, enabling C++ objects to serialize into typed trace protos.
- Important symbols: `TracedProto<MessageType>`, `AddDebugAnnotations`, `WriteNestedMessage`, `Set`, `AppendValue`, `AppendFrom`, `WriteIntoTracedProto`, `WriteTracedProtoField`, `TypedProtoWriterImpl`.
- Dependencies/integration: bridges typed trace serialization with `TracedValue`, protozero field metadata, and custom `TraceFormatTraits`/`WriteIntoTrace` methods.
- Risks/study notes: static assertions strictly validate field ownership, repetition type, and message-ness. Nested/repeated field handling is dispatched at compile time, which is good for inlining but template-heavy.
