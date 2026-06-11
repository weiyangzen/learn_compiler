# Research: sources/perfetto/include/perfetto/tracing/internal/tracing_backend_fake.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/tracing_backend_fake.h`
- Purpose: fake backend that rejects tracing-session creation attempts.
- Important symbols: `TracingBackendFake`, singleton `GetInstance()`, overridden `ConnectProducer`/`ConnectConsumer`.
- Dependencies/integration: fallback/test/error path backend implementing the same `TracingBackend` interface.
- Risks/study notes: callers must expect connection failure; implementation details are out of line.
