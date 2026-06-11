# Research: sources/perfetto/include/perfetto/tracing/internal/system_tracing_backend.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/system_tracing_backend.h`
- Purpose: built-in producer/consumer backends that connect to the system `traced` daemon over Perfetto IPC.
- Important symbols: `SystemProducerTracingBackend`, `SystemConsumerTracingBackend`, both with singleton `GetInstance()` and connection overrides.
- Dependencies/integration: selected by `Tracing::Initialize(kSystemBackend)` and `Tracing::NewTrace(kSystemBackend)`.
- Risks/study notes: producer and consumer are split classes, which matters for link-time dead-code elimination and optional consumer support.
