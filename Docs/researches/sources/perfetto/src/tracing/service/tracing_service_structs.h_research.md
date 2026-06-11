# Research: sources/perfetto/src/tracing/service/tracing_service_structs.h

Source group: `group-007559-7742fb135689`
Grouped report: `Docs/researches/groups/group-007559-7742fb135689_research.md`

## `sources/perfetto/src/tracing/service/tracing_service_structs.h`
Provides shared tracing-service data structures used across implementation units to avoid dependency cycles.

Important symbols:
- `TriggerInfo`: trace trigger metadata (`boot_time_ns`, trigger/producer names, producer UID, delay).
- `PendingClone`: clone-in-progress state, including pending flush count, per-buffer cloned `TraceBuffer`s, cloned timestamps, weak consumer reference, filter-skip flag, optional trigger metadata, start timestamp, and output file FD.
- `PendingFlush`: set of producer IDs awaiting flush completion plus callback.
- `TriggerHistory`: sortable record of `(timestamp_ns, name_hash)` with ordering by timestamp only.
- `RegisteredDataSource`: pairs `ProducerID` with `DataSourceDescriptor`.
- `DataSourceInstance`: active data-source instance state/config with flags for start/stop notifications, incremental-state clearing, and `no_flush`; includes `DataSourceInstanceState` enum (`CONFIGURED`, `STARTING`, `STARTED`, `STOPPING`, `STOPPED`).

Dependencies and integration:
- Uses tracing-core/public service types (`basic_types.h`, `tracing_service.h`, `DataSourceConfig`, `DataSourceDescriptor`).
- References `TraceBuffer` and `ConsumerEndpointImpl` by forward declaration.
- `PendingFlush::callback` uses `ConsumerEndpoint::FlushCallback`, tying these structs to the public consumer API.

Risks:
- `PendingClone::buffers` may contain `nullptr` entries until flushing finishes; consumers must not assume completeness.
- `TriggerHistory::operator<` ignores `name_hash`, so equal timestamps compare equivalent even with different names; acceptable for timestamp ordering, but lossy if used in ordered containers requiring total distinction.
- `DataSourceInstance` is non-copyable, reinforcing ownership/statefulness but making container operations more constrained.

Study notes:
- This header isolates low-level service coordination records from the much larger `TracingSession`.
- `no_flush` and `handles_incremental_state_clear` are especially relevant to trace consistency and reset semantics.
