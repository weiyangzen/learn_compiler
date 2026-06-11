# Research: sources/perfetto/src/tracing/internal/in_process_tracing_backend.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/internal/in_process_tracing_backend.cc`
Purpose: backend that connects producers/consumers directly to an in-process `TracingService`. It lazily creates the service with `InProcessSharedMemory::Factory` and enables SMB scraping.

Important symbols/config: singleton `GetInstance()`, `ConnectProducer()`, `ConnectConsumer()`, and `GetOrCreateService()`. Dependencies are `TaskRunner`, `TracingService`, `ClientIdentity`, and `InProcessSharedMemory`.

Integration/risk notes: this backend shares process/thread context with the service, so deadlock comments around stall mode are especially relevant. The service is singleton-like per backend instance and reuses the caller’s task runner as its execution context.
