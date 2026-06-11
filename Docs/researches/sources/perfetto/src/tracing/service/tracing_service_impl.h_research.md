# Research: sources/perfetto/src/tracing/service/tracing_service_impl.h

Source group: `group-007558-5a7f2cab6736`
Grouped report: `Docs/researches/groups/group-007558-5a7f2cab6736_research.md`

## `sources/perfetto/src/tracing/service/tracing_service_impl.h`

Purpose: declares `TracingServiceImpl`, the concrete `TracingService` implementation and the service’s main coordination API/state holder.

Important symbols/configuration:
- Public constants define major ABI/service limits:
  - `kMaxShmSize`
  - `kSyncMarker`
  - `kMaxTracePacketSliceSize`
  - `kWriteIntoFileChunkSize`
- Public API splits along caller roles:
  - producer-side entrypoints: registration, chunk copy/patching, flush/data-source notifications, trigger activation.
  - consumer-side entrypoints: attach/detach, enable/change config, start/disable/flush/clone/read/free.
  - service interface overrides: `ConnectProducer`, `ConnectConsumer`, `ConnectRelayClient`, `SetSMBScrapingEnabled`.
- Private helpers reflect the major internal subsystems:
  - session lookup/state management (`GetTracingSession*`, `UpdateMemoryGuardrail`, `On*Timeout`).
  - data-source lifecycle (`SetupDataSource`, `StartDataSourceInstance`, `StopDataSourceInstance`).
  - readout/serialization (`ReadBuffers`, `MaybeFilterPackets`, `MaybeCompressPackets`, emit helpers).
  - clone pipeline (`GetFlushableDataSourceInstancesForBuffers`, `DoCloneBuffers`, `FinishCloneSession`).
- Member state shows the architecture:
  - injectable dependencies: `clock_`, `random_`, `shm_factory_`, `init_opts_`.
  - ID generators/counters: producer/data-source/session/flush IDs, `buffer_ids_`.
  - registries: `data_sources_`, `producers_`, `relay_clients_`, `tracing_sessions_`, `buffers_`.
  - policy/state flags: `smb_scraping_enabled_`, `lockdown_mode_`.
  - metrics/guardrails: trigger history, session throttling map, discarded chunk/patch counters.
  - threading model: `PERFETTO_THREAD_CHECKER(thread_checker_)` and `base::WeakRunner weak_runner_`.

Dependencies:
- Pulls in endpoint/session/struct definitions from neighboring service headers.
- Uses Perfetto core tracing types (`TraceStats`, `CommitDataRequest`, `ClientIdentity`, `TracingService`, `ForwardDecls`).
- Depends on `base::WeakRunner`, UUID, circular queue, status/logging utilities.
- Forward-declares `protozero::MessageFilter` and several Perfetto runtime classes to keep header coupling bounded.

Integration role:
- This header is the contract between endpoint implementations and the service core.
- It exposes enough surface for producers/consumers/relay clients to drive the service while keeping packet emission, cloning, filtering, and scheduling internals private.
- The state layout makes clear that the service is single-thread-affine and centrally owns all live sessions and buffers.

Risks:
- Large surface area and many friend-like interactions with endpoint/session internals mean API changes can ripple widely.
- Raw pointers in maps (`ProducerEndpointImpl*`, `RelayEndpointImpl*`) require strict lifetime discipline outside the header.
- The single class concentrates multiple concerns; maintainability depends on preserving clear subsystem boundaries in implementation.

Study notes:
- Use this header as the map before reading the `.cc`: public methods correspond closely to IPC-driven events.
- Group private methods by concern when studying: lookup/state, data-source orchestration, packet emission, flushing, cloning.
- The member list is useful for reconstructing ownership and lifetime rules without needing unavailable files.
