# Research: sources/perfetto/src/tracing/service/tracing_service_session.cc

Source group: `group-007559-7742fb135689`
Grouped report: `Docs/researches/groups/group-007559-7742fb135689_research.md`

## `sources/perfetto/src/tracing/service/tracing_service_session.cc`
Implements the small behavioral core of `TracingSession`: constructor initialization, clone authorization, packet-sequence allocation, data-source lookup, and aggregate start/stop checks.

Important symbols:
- `TracingSession::TracingSession(...)`: captures session identity, consumer pointer/UID, config, and task runners; also pre-registers `lifecycle_events` history sizes for `all_data_sources_flushed` and `flush_started` with depth `64`.
- `IsCloneAllowed(uid_t)`: allows clone for root, same-UID consumer, and on Android `AID_SHELL` when `config.bugreport_score() > 0`.
- `GetPacketSequenceID(MachineID, ProducerID, WriterID)`: stable mapping from `(machine, producer, writer)` to per-session `PacketSequenceID`, starting after `kServicePacketSequenceID`.
- `GetDataSourceInstance(...)`, `AllDataSourceInstancesStarted()`, `AllDataSourceInstancesStopped()`.

Dependencies and integration:
- Depends on `TracingSession` state declared in `tracing_service_session.h`.
- Uses proto field numbers from `tracing_service_event.pbzero.h` to preconfigure event retention.
- Relies on `ConsumerEndpointImpl` internals (`consumer->uid_`), so session creation assumes a live non-null consumer pointer.
- Session helpers are clearly meant for broader service logic in tracing-service implementation code not shown here.

Risks:
- Constructor dereferences `consumer` unconditionally to initialize `consumer_uid`; despite `consumer_maybe_null` later being nullable, initial creation cannot tolerate null.
- `GetDataSourceInstance` linearly scans a `multimap`; correctness is simple, but lookup cost grows with instance count.
- `AllDataSourceInstancesStarted/Stopped` return `true` for an empty instance set because of `std::all_of`, which may or may not be intended by higher-level code.

Study notes:
- This file is narrowly about session-local bookkeeping, not orchestration.
- The lifecycle event retention asymmetry is important: most event types default to history `1`, while flush-related events keep up to `64`.
