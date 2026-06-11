# Research: sources/perfetto/src/tracing/internal/tracing_muxer_impl.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/internal/tracing_muxer_impl.cc`
- Purpose: concrete implementation of Perfetto’s SDK-side tracing multiplexer. It bridges public `Tracing` APIs to one or more producer/consumer backends, manages data source lifecycle, startup tracing adoption/abortion, trigger delivery, and trace-writer creation across reconnects.
- Important symbols:
  - `NonReentrantTaskRunner`: wraps a `base::TaskRunner` and marks tracing TLS during task-runner operations to prevent accidental trace-point re-entrancy from user task runners.
  - `StopArgsImpl` / `FlushArgsImpl`: expose `HandleStopAsynchronously()` / `HandleFlushAsynchronously()` by moving out stored closures.
  - `ProducerImpl`: producer-side adapter for one backend/service connection. Tracks `connection_id_`, `service_`, `dead_services_`, registered data sources, pending flushes, startup buffer reservations, and reconnect behavior.
  - `ConsumerImpl`: consumer-side adapter for one tracing session. Buffers pending setup/start/stop/stats/query/clone work until connection; forwards service callbacks back onto the muxer task runner.
  - `TracingSessionImpl` / `StartupTracingSessionImpl`: thread-safe public RAII wrappers that post all work onto the muxer thread; blocking variants use `WaitableEvent`.
  - `ComputeBufferExhaustedPolicy(...)`: maps config enum to runtime `BufferExhaustedPolicy`, honoring `DataSourceParams`.
  - `MaybeAdoptStartupTracingInDataSource(...)`: matches a live startup-tracing data source instance to a real service-issued `SetupDataSource`.
- Dependencies:
  - Core tracing interfaces: `ProducerEndpoint`, `ConsumerEndpoint`, `SharedMemoryArbiter`, `TraceWriter`, `TracePacket`, `TraceStats`, `TracingServiceState`.
  - SDK internals: `DataSourceStaticState`, `InterceptorTraceWriter`, `NullTraceWriter`, fake backends/muxer for fallback and testing.
  - Base utilities: task runner, TLS/thread checking, time, wait events, hashing, logging.
- Integration role:
  - Registration path: `RegisterDataSource` posts registration into `data_sources_`, then `UpdateDataSourceOnAllBackends()` reflects descriptors into connected producer backends.
  - Producer control path: service callbacks land in `ProducerImpl`, which invoke `SetupDataSource`, `StartDataSource`, async stop/flush, and incremental-state clearing on the muxer.
  - Consumer control path: `CreateTracingSession` allocates a `ConsumerImpl` under the chosen backend; `Setup/Start/Stop/ReadTrace/GetTraceStats/QueryServiceState/CloneTrace` all flow through that consumer.
  - Startup tracing path: `CreateStartupTracingSession` forces producer-provided SMB use when needed, pre-starts matching data sources with reservation IDs, and later either adopts them into service sessions or aborts them.
  - Reconnect path: producer disconnect stops active data sources, preserves old endpoints in `dead_services_` until old writers drain, then re-initializes the backend connection.
- Risks:
  - Concurrency is the core complexity: `service_` is an atomic `shared_ptr`, `valid_instances` is atomically published, and several flows rely on connection-id checks to reject stale async stop/flush completions.
  - `ResetForTesting()` cannot fully destroy the muxer because trace writers may still exist on arbitrary threads; this intentionally leaks/reuses state and keeps dead backends alive until references disappear.
  - Startup tracing is stateful and easy to misuse: reservation counters can exhaust, abort/adopt sequencing depends on exact matching of backend/connection/session IDs, and timeout-driven abort tasks can outlive tests.
  - `ReadTrace` rebuilds a contiguous byte buffer from packet slices; correctness depends on packet preamble/slice ordering from the service.
- Study notes:
  - Read this file with the header alongside it; the nested structs in the header define the long-lived state this `.cc` mutates.
  - Trace the lifecycle in order: `Initialize` -> backend registration -> `CreateTracingSession` / `RegisterDataSource` -> `ProducerImpl::OnConnect` / `ConsumerImpl::OnConnect`.
  - For startup tracing, focus on `SetupDataSourceImpl`, `StartDataSource`, `AbortStartupTracingSession`, and `MaybeAdoptStartupTracingInDataSource`.
  - For shutdown/test semantics, focus on `DestroyStoppedTraceWritersForCurrentThread`, `ResetForTesting`, and `Shutdown`.
