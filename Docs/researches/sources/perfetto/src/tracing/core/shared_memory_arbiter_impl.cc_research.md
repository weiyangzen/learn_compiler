# Research: sources/perfetto/src/tracing/core/shared_memory_arbiter_impl.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/core/shared_memory_arbiter_impl.cc`
Purpose: producer-side coordinator for shared-memory chunk allocation, commit batching, startup-buffer binding, and optional shared-memory emulation. Core paths are `GetNewChunk()`, `UpdateCommitDataRequest()`, `FlushPendingCommitDataRequests()`, `CreateTraceWriterInternal()`, and startup-binding helpers.

Important symbols/config: `kMaxCommitDataRequestChunkSize`, reservation-ID encoding via `MakeTargetBufferIdForReservation()`, `default_page_layout`, `fully_bound_` vs `was_always_bound_`, batching flags `delayed_flush_scheduled_`/`immediate_flush_scheduled_`, and direct patching gates. Dependencies are `SharedMemoryABI`, `CommitDataRequest`, `TracingService::ProducerEndpoint`, `TaskRunner`, `TraceWriterImpl`, and `NullTraceWriter`.

Integration/risk notes: this is the ordering and backpressure choke point between writers and the service; it must preserve commit order across threads and avoid deadlocks on the IPC thread. Subtle areas are stall-mode behavior, placeholder buffer replacement for startup tracing, producer-side patching of in-flight chunks, and emulation-mode request splitting where chunk patches are only best-effort bounded.
