# Research: sources/perfetto/src/tracing/internal/system_tracing_backend.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/internal/system_tracing_backend.cc`
Purpose: real system backend for IPC-based producer/consumer connections. It optionally creates producer-provided shared memory and an unbound arbiter before connecting via IPC clients.

Important symbols/config: `SystemProducerTracingBackend::ConnectProducer()`, `SystemConsumerTracingBackend::ConnectConsumer()`, build-flag guards, default socket helpers, and OS-specific shared-memory implementations. Dependencies are IPC client classes, tracing service constants, and platform shared-memory backends.

Integration/risk notes: producer setup is configuration-heavy: shmem size/page defaults are filled only when producer-provided SMB is enabled. Consumer support is compiled out behind `PERFETTO_SYSTEM_CONSUMER`, with a hard fatal otherwise.
