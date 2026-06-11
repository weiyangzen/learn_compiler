# Research: sources/perfetto/src/tracing/service/tracing_service_endpoints_impl.cc

Source group: `group-007557-115e0973b0c7`
Grouped report: `Docs/researches/groups/group-007557-115e0973b0c7_research.md`

## `sources/perfetto/src/tracing/service/tracing_service_endpoints_impl.cc`
Purpose: concrete implementation of tracing service endpoints for consumers, producers, and relay clients, bridging API-facing endpoint calls onto `TracingServiceImpl`, shared-memory commit flow, async task dispatch, observable-event delivery, and service-state/capability queries.

Important symbols/configuration:
- Local helper `EncodeCommitDataRequest(...)` packs producer ID, move/patch counts, and flush presence into an `int32_t` for metatracing.
- `ConsumerEndpointImpl`:
  - validates active session before operations like `StartTracing`, `DisableTracing`, `ReadBuffers`, `Flush`, `FreeBuffers`
  - batches `ObservableEvents` via `AddObservableEvents()` and posts them asynchronously
  - `QueryServiceState(...)` serializes producers, data sources, and tracing sessions into `TracingServiceState`
  - `QueryCapabilities(...)` advertises clone-session and observable-event support
  - `CloneSession(...)` delegates to `service_->FlushAndCloneSession`
- `ProducerEndpointImpl`:
  - tracks writer registrations in `writers_`
  - `CommitData(...)` is the main producer-to-service ingest path
  - supports two commit modes:
    - shared-memory acquisition via `TryAcquireChunkForReading`
    - inline IPC payload via `entry.data()`
  - extracts `writer_id`, `chunk_id`, packet count/flags from `SharedMemoryABI::ChunkHeader`
  - forwards payload to `service_->CopyProducerPageIntoLogBuffer(...)`
  - releases acquired SMB chunks with `ReleaseChunkAsFree(...)`
  - applies patches and flush acknowledgements after move processing
  - `SetupSharedMemory(...)` initializes `SharedMemoryABI` and optionally creates in-process `SharedMemoryArbiterImpl`
- `RelayEndpointImpl`:
  - caches serialized system info
  - keeps the last five clock-sync snapshots in `base::CircularQueue`

Dependencies:
- `TracingServiceImpl` is the central dependency for all endpoint actions.
- Uses Perfetto base/runtime utilities: `TaskRunner`, `WeakRunner`, `WeakPtrFactory`, file IO helpers, metatrace, version string helpers.
- Uses tracing-core API/interfaces: `Consumer`, `Producer`, `TraceWriter`, `TracingServiceCapabilities`, `TracingServiceState`, `SharedMemoryABI`.
- Android-only freeze detection depends on `/sys/fs/cgroup/.../cgroup.freeze` paths and `base::OpenFile`/`base::Read`.

Integration role:
- This is the service-side façade that IPC layers or in-process clients talk to.
- `ProducerEndpointImpl::CommitData` is the handoff point from producer-owned chunk state into trace-buffer ingestion and patch application.
- `ConsumerEndpointImpl` mediates async callbacks so service-thread operations do not directly reenter client code.
- The relay endpoint provides cross-machine metadata/clock synchronization for traced relay scenarios.

Risks:
- `CommitData(...)` handles untrusted producer input; malformed chunk sizes, bogus page indexes, and serialized inline chunk payloads are intentionally tolerated/skipped rather than trusted.
- Callback ordering is important: comment explicitly says `CommitDataCallback` must remain synchronous in-callstack.
- Consumer observable events are coalesced through a single pending `ObservableEvents`; reentrancy is handled carefully by moving the unique_ptr before callback.
- Android frozen-process detection is best-effort and path-sensitive; failures only log.
- `SetupSharedMemory(...)` assumes page size is KB-aligned and initializes both ABI and optional in-process arbiter consistently.

Study notes:
- `CommitData(...)` is the highest-value function to trace alongside `trace_buffer_v2_unittest.cc`; it shows how chunk metadata reaches the service buffer.
- The consumer methods are mostly thin guards/delegations, but `QueryServiceState(...)` exposes what state the service considers externally observable.
- Pay attention to comments about memory ordering around `TryAcquireChunkForReading()` and `ReleaseChunkAsFree()`; they define the ABI contract with producers.
