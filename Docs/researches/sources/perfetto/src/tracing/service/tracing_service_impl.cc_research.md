# Research: sources/perfetto/src/tracing/service/tracing_service_impl.cc

Source group: `group-007558-5a7f2cab6736`
Grouped report: `Docs/researches/groups/group-007558-5a7f2cab6736_research.md`

## `sources/perfetto/src/tracing/service/tracing_service_impl.cc`

Purpose: main implementation of Perfetto’s central tracing service. It owns producer/consumer/relay connections, validates and instantiates `TraceConfig`, allocates shared memory and trace buffers, starts/stops data sources, drains packets to IPC or files, emits service-side metadata packets, enforces guardrails, and supports trigger-based tracing and session cloning.

Important symbols/configuration:
- `TracingService::CreateInstance(...)` builds the service with `ClockImpl` and `RandomImpl`.
- Local constants encode service policy and limits: buffer/session caps (`kMaxBuffersPerConsumer`, `kMaxConcurrentTracingSessions`), trace duration/file write defaults, trigger startup timeout, guardrail maxima, lifecycle event caps, and file write batching.
- Helper functions:
  - `EnsureValidShmSizes(...)` clamps/validates SMB size/page size against ABI and service limits.
  - `NameMatchesFilter(...)` supports exact and regex matching for producer/machine filters.
  - `CreateTraceFile(...)` enforces Android path restrictions and safe file creation.
  - `AppendOwnedSlicesToPacket(...)` and `SerializeAndAppendPacket(...)` normalize packet slice ownership/serialization.
- Core session lifecycle methods:
  - connection: `ConnectProducer`, `ConnectConsumer`, `ConnectRelayClient`, detach/attach helpers.
  - config/start/stop: `EnableTracing`, `ChangeTraceConfig`, `StartTracing`, `DisableTracing`, `FlushAndDisableTracing`, `FreeBuffers`.
  - readout: `ReadBuffersIntoConsumer`, `ReadBuffersIntoFile`, `ReadBuffers`, `WriteIntoFile`.
  - coordination: `SetupDataSource`, `StartDataSourceInstance`, `StopDataSourceInstance`, `NotifyDataSourceStarted/Stopped`, `Flush`, `FlushDataSourceInstances`.
  - trigger/clone: `ActivateTriggers`, `OnStartTriggersTimeout`, `FlushAndCloneSession`, `DoCloneBuffers`, `FinishCloneSession`.
- Service-emitted metadata packets include trace config, UUID, clock snapshots, lifecycle events, stats, system info, provenance, triggers, remote sync/system info, ProtoVM instances, and extension descriptors.
- Security-sensitive packet ingestion path is `CopyProducerPageIntoLogBuffer` plus `ApplyChunkPatches`; both treat producer payload as untrusted.

Dependencies:
- Heavy use of Perfetto core/service types: `TraceConfig`, `TraceBuffer{V1,V2,V1WithV2Shadow}`, `TracingSession`, endpoint impls, `SharedMemoryABI`, `PacketStreamValidator`, `SharedMemoryArbiterImpl`.
- Proto/protozero integration for trace packet construction and optional filtering (`protozero::MessageFilter`).
- Platform/base utilities for logging, clocks, files, regex, scheduler boosting, watchdog memory limits, system info, UUIDs.
- Android-only hooks for statsd logging and Traceur notification; relay/multi-machine support via `RelayEndpointImpl`.

Integration role:
- This file is the orchestration layer between IPC-facing endpoints and lower-level buffer/ABI machinery.
- Producers register data sources and commit shared-memory chunks; consumers drive trace session configuration and readback.
- It translates consumer-relative config into producer-global IDs (`BufferID`, `DataSourceInstanceID`) and injects trusted service metadata into emitted trace packets.
- It also mediates newer features layered onto core tracing: multi-machine relay, ProtoVM, trace filtering/compression, clone snapshots, file streaming, and guardrail enforcement.

Risks:
- Very stateful: many transitions across `CONFIGURED`, `STARTED`, `DISABLING_WAITING_STOP_ACKS`, `DISABLED`, `CLONED_READ_ONLY`; subtle ordering bugs are possible.
- Malicious producer model is explicit; correctness depends on buffer/packet validation and target-buffer authorization checks remaining complete.
- `ChangeTraceConfig` only partially supports live updates; callers could assume broader mutability than exists.
- Trigger and clone logic interact with timeouts, file streaming, transfer-on-clone, and buffer clearing; regressions here can silently change trace contents.
- File-write mode has multiple policy branches (`write_flush_mode`, `file_write_period_ms`, max file size, compression/filtering), so behavior can diverge across configs.
- Multi-machine and remote shmem emulation paths are specialized and easy to miss in testing.
- Memory pressure is a first-class concern: buffer cloning, filtering, compression, and write batching all allocate.

Study notes:
- Read `EnableTracing` first: it captures most service invariants, validation, and session setup policy.
- Then follow the runtime path `StartTracing -> Flush/Disable -> ReadBuffers`.
- For security review, focus on `CopyProducerPageIntoLogBuffer`, `ApplyChunkPatches`, `ScrapeSharedMemoryBuffers`, and packet validation/trusted field injection in `ReadBuffers`.
- For feature mapping, separate concerns by subsystem: config validation, data-source orchestration, buffer transport, metadata emission, trigger handling, and clone handling.
