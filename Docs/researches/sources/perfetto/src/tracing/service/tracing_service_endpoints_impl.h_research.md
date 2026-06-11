# Research: sources/perfetto/src/tracing/service/tracing_service_endpoints_impl.h

Source group: `group-007557-115e0973b0c7`
Grouped report: `Docs/researches/groups/group-007557-115e0973b0c7_research.md`

## `sources/perfetto/src/tracing/service/tracing_service_endpoints_impl.h`
Purpose: declarations for the concrete producer, consumer, and relay endpoint implementations used by `TracingServiceImpl`. This header defines the state each endpoint retains and the service-facing helper methods beyond the public `TracingService::*Endpoint` interfaces.

Important symbols/configuration:
- `ProducerEndpointImpl` state:
  - identity and ownership: `id_`, `client_identity_`, `service_`, `producer_`
  - SMB state: `shared_memory_`, `shared_buffer_page_size_kb_`, `shmem_abi_`, producer-provided flag
  - producer metadata: `name_`, `machine_name_`, `sdk_version_`
  - mode flags: `in_process_`, `smb_scraping_enabled_`
  - authorization/tracking:
    - `allowed_target_buffers_`
    - `writers_` mapping `WriterID -> BufferID`
  - optional in-process arbiter: `inproc_shmem_arbiter_`
- Convenience/query methods:
  - `is_allowed_target_buffer(...)`
  - `buffer_id_for_writer(...)`
  - `IsShmemEmulated()`
  - `uid()`, `pid()`, `client_identity()`
- `ConsumerEndpointImpl` state:
  - `task_runner_`, `service_`, `consumer_`, `uid_`
  - `tracing_session_id_`
  - `observable_events_mask_`
  - pending `observable_events_`
  - weak-pointer factory for async callback safety
- `RelayEndpointImpl` state:
  - `relay_client_id_`
  - cached `serialized_system_info_`
  - bounded `synced_clocks_`
  - nested `SyncedClockSnapshots` struct storing sync mode and paired client/host clock vectors

Dependencies:
- Base utilities: circular queue, clock snapshots, thread checker, weak pointer/runner, scoped file.
- Tracing-core APIs: `ObservableEvents`, `SharedMemoryABI`, `TracingService`, forward declarations.
- Forward-declared internal types: `TracingServiceImpl`, `DataSourceInstance`, `TracingSession`, `TriggerInfo`, `SharedMemoryArbiterImpl`.

Integration role:
- This header defines the contract between `TracingServiceImpl` and its endpoint helpers.
- The extra non-interface methods (`SetupDataSource`, `OnFreeBuffers`, `OnDataSourceInstanceStateChange`, `NotifyCloneSnapshotTrigger`, etc.) show what service internals can drive on endpoints beyond direct client requests.
- Friend declarations indicate tight coupling: `TracingServiceImpl` and, in some cases, other endpoint classes reach private state directly.

Risks:
- `writers_` and `allowed_target_buffers_` are explicitly untrusted producer-originated metadata; callers must still validate buffer permissions before use.
- Lifetime is async-heavy: weak-pointer and weak-runner fields are essential because tasks may outlive endpoint destruction.
- The header exposes several mutable service-owned fields with friend access, increasing coupling and making invariants more distributed.

Study notes:
- Read this header as a map of long-lived endpoint state, then use the `.cc` file to see mutation sites.
- `smb_scraping_enabled_` is declared here but not exercised in the visible implementation body; it likely matters elsewhere in service logic, so avoid assuming semantics from this file alone.
- The comments on `allowed_target_buffers_` and `writers_` are important: they explain the security model for writer-to-buffer enforcement.
