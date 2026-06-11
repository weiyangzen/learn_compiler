# Research: sources/perfetto/include/perfetto/ext/tracing/core/consumer.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/consumer.h`
Abstract callback interface for trace consumers. The lifecycle covers connect/disconnect, tracing disabled, streamed `OnTraceData`, attach/detach, stats, observable events, and clone-session completion via `OnSessionClonedArgs`. Integration role is transport-neutral consumer API; risks are callback ordering/streaming semantics and default non-pure `OnSessionCloned`, which signals compatibility baggage.
