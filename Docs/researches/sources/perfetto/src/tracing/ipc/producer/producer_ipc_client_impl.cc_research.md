# Research: sources/perfetto/src/tracing/ipc/producer/producer_ipc_client_impl.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/producer/producer_ipc_client_impl.cc`
- Purpose: IPC-backed implementation of `TracingService::ProducerEndpoint`.
- Important symbols:
  - `ProducerIPCClient::Connect(...)` overloads: construct `ProducerIPCClientImpl` from socket name or explicit `ConnArgs`.
  - Constructor: optionally binds producer-provided shared memory/arbiter up front; otherwise creates/binds IPC client immediately or via async socket creation callback.
  - `OnConnect`: sends `InitializeConnection`, requests async command stream via `GetAsyncCommand`, and flushes queued `Sync()` callbacks.
  - `OnConnectionInitialized`: stores negotiated transport capabilities (`using_shmem_provided_by_producer`, direct SMB patching, shmem emulation) and calls `Producer::OnConnect()`.
  - `OnServiceRequest(...)`: dispatches service commands for setup/start/stop data source, tracing setup, flush, and clear-incremental-state. Includes compatibility shim synthesizing setup on older services that only send start.
  - Producer-facing RPCs: register/update/unregister data source, register/unregister trace writer, commit data, notify data source started/stopped, activate triggers, sync.
  - Shared-memory operations: `CreateTraceWriter`, `MaybeSharedMemoryArbiter`, `NotifyFlushComplete`, `shared_memory()`, `shared_buffer_page_size_kb()`.
- Dependencies:
  - IPC client/proxy, producer/core tracing interfaces, shared memory ABI/arbiter, `InProcessSharedMemory` for shmem emulation, `PosixSharedMemory` or `SharedMemoryWindows`, version helpers.
- Integration role:
  - This is the transport implementation underneath `TracingMuxerImpl::ProducerImpl`.
  - It handles transport negotiation for three notable modes:
    - service-provided shared memory,
    - producer-provided shared memory for startup tracing,
    - socket-only “shared memory emulation” used behind relay service transports.
- Risks:
  - Lifetime is delicate: `OnDisconnect()` may delete `this` via upstream `Producer`.
  - `ScheduleDisconnect()` exists because the IPC layer cannot disconnect mid-handler; protocol violations must unwind in two phases.
  - Compatibility behavior with older services is embedded here, especially setup/start ordering and optional features.
  - Producer-side SMB scraping in emulation mode depends on accurate `writers_for_scraping_` bookkeeping.
- Study notes:
  - Read `OnServiceRequest` and `OnConnectionInitialized` first; they explain most protocol behavior.
  - Compare shared-memory setup paths carefully: producer-provided SMB and service-provided SMB take different initialization routes.
