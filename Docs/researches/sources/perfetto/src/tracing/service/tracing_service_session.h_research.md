# Research: sources/perfetto/src/tracing/service/tracing_service_session.h

Source group: `group-007559-7742fb135689`
Grouped report: `Docs/researches/groups/group-007559-7742fb135689_research.md`

## `sources/perfetto/src/tracing/service/tracing_service_session.h`
Defines `TracingSession`, the central mutable state container for one tracing session owned by a consumer.

Important symbols/configuration:
- `enum State`: `DISABLED`, `CONFIGURED`, `STARTED`, `DISABLING_WAITING_STOP_ACKS`, `CLONED_READ_ONLY`.
- Timeout helpers:
  - `flush_timeout_ms()` falls back to `kDefaultFlushTimeoutMs`.
  - `data_source_stop_timeout_ms()` falls back to `kDataSourceStopTimeoutMs`.
- Core collections:
  - `data_source_instances` as `std::multimap<ProducerID, DataSourceInstance>`.
  - `pending_flushes`, `pending_clones`.
  - `buffers_index` mapping session-local buffer index to global `BufferID`.
  - `packet_sequence_ids` keyed by `(MachineID, ProducerID, WriterID)`.
- Output/trace state:
  - emission flags (`should_emit_stats`, `should_emit_sync_marker`, `did_emit_initial_packets`, remote clock/protovm flags).
  - compression/filtering fields (`compress_deflate`, `trace_filter`, filter counters).
  - file-output fields (`write_into_file`, `flush_strategy`, `periodic_flush_ms`, `fflush_post_write`, size accounting).
- Lifecycle/event capture:
  - `LifecycleEvent` ring-buffered timestamps by proto field id.
  - `ArbitraryLifecycleEvent`, `slow_start_event`, `last_flush_events`.
  - clock snapshot storage and periodic tasks.
- Identity/security:
  - immutable `id`, immutable `consumer_uid`, `detach_key`, `trace_uuid`, optional `clone_trigger`, optional `priority_boost`.

Dependencies and integration:
- Pulls in tracing-core types (`TraceConfig`, `DataSourceConfig`, basic IDs), base utilities (`PeriodicTask`, `ScopedFile`, `ScopedSchedBoost`, `Uuid`, `ClockSnapshotVector`, `CircularQueue`), and shared service structs from `tracing_service_structs.h`.
- Forward-declares `protozero::MessageFilter`, `base::TaskRunner`, `ConsumerEndpointImpl`.
- Comments explicitly tie future field additions to clone semantics via `DoCloneSession()` in unseen code.

Risks:
- This struct is large and stateful; invariants are largely comment-enforced rather than type-enforced.
- Mixed concerns live together: authorization, lifecycle, buffering, file streaming, filtering, stats, clone metadata, and scheduling.
- Clone behavior is fragile: the closing note warns that adding fields requires deliberate copy/non-copy handling elsewhere.
- `consumer_maybe_null` can detach while `consumer_uid` remains authoritative; callers must respect that distinction.

Study notes:
- This header is the best map of tracing-service session state.
- `LifecycleEvent` vs `ArbitraryLifecycleEvent` suggests two event paths: compact timestamp-only events and fully serialized trace packets.
- `FlushStrategy` shows file-output mode can materially change trace draining behavior.
