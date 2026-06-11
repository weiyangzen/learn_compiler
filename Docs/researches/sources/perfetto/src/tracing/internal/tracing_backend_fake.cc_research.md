# Research: sources/perfetto/src/tracing/internal/tracing_backend_fake.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/internal/tracing_backend_fake.cc`
Purpose: unsupported backend that still satisfies tracing interfaces enough for the SDK to behave predictably when no real backend exists. It returns endpoints that connect/disconnect in controlled ways and no-op most operations.

Important symbols/config: `UnsupportedProducerEndpoint`, `UnsupportedConsumerEndpoint`, async `OnConnect`/`OnDisconnect` posting via `WeakPtrFactory`, and `TracingBackendFake::ConnectProducer/ConnectConsumer()`. Dependencies are endpoint interfaces, `TaskRunner`, and commit/flush callback types.

Integration/risk notes: producer fake allows “connected but never tracing” semantics so the SDK can keep running; consumer fake disconnects immediately so sessions fail fast. `CreateTraceWriter()` returns `nullptr`, so code assuming a backend-backed writer exists would break unless guarded upstream.
