# Research: sources/lttng-tools/src/bin/lttng-sessiond/domain-orchestrator.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/domain-orchestrator.hpp`
- Purpose: defines the abstract runtime orchestration contract for a tracing domain inside a recording session.
- Important symbols: `domain_orchestrator` pure virtual methods cover channel/event/context lifecycle, process-attribute tracking, start/stop, rotate/clear/open_packets, snapshotting, metadata/statedump regeneration, memory reclamation/usage queries, and runtime stats; `recording_channel_runtime_stats` is the consumer-reported aggregate; exception subclasses encode operational failure categories.
- Dependencies: config-layer forward declarations, channel-memory result types, chrono/optional, `consumer_output`, and common exception/format support.
- Integration role: this is the key interface between persisted session configuration and live tracer/consumer resources; concrete kernel and UST orchestrators implement it.
- Risks: many lookups are specified to use configuration object pointer identity, so object stability is a hard invariant; errors are exception-based here while lower layers often use integer status codes.
- Study notes: this header is a good architectural overview for subset A: configuration objects are the authoritative keys, orchestrators realize them.
