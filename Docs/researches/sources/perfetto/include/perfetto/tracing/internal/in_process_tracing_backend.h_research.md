# Research: sources/perfetto/include/perfetto/tracing/internal/in_process_tracing_backend.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/in_process_tracing_backend.h`
- Purpose: built-in backend that hosts a `TracingService` inside the process for app-local tracing.
- Important symbols: `InProcessTracingBackend`, singleton `GetInstance()`, overrides `ConnectProducer` and `ConnectConsumer`, private `GetOrCreateService`.
- Dependencies/integration: implements `TracingBackend`; `Tracing::Initialize(kInProcessBackend)` wires this in through factory indirection.
- Risks/study notes: service lifetime is backend-owned via `std::unique_ptr<TracingService>`. Actual service/thread behavior is out of line, so only ownership and API surface are visible here.
