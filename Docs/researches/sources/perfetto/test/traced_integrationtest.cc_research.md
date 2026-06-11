# Research: sources/perfetto/test/traced_integrationtest.cc

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/traced_integrationtest.cc`
Purpose: daemon/service integration tests for `traced`, fake producers/consumers, shmem modes, filtering, detach/reattach, large IPC responses, and multi-socket producer setups. Important symbols are `TestHelper`, `FakeProducer`, `TraceConfig`, `NullConsumerEndpointForTesting`, and explicit use of `protozero::FilterBytecodeGenerator`. Dependencies span tracing core/service headers, base IPC/socket/file helpers, generated trace/config protos, and platform build flags. Integration role: exercises real tracing-service lifecycle and IPC behavior rather than SQL/query behavior, making it a core runtime regression suite. Risks: many tests rely on timing, watchdog behavior, socket semantics, and large-packet chunking, so they are more environment-sensitive than pure unit tests; platform-gated tests cover important but non-universal paths.
