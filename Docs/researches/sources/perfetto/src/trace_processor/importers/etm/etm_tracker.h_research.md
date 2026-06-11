# Research: sources/perfetto/src/trace_processor/importers/etm/etm_tracker.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/etm_tracker.h`
Purpose: small `Destructible` service object for ETM storage population. Public surface is `Finalize`, `AddSessionData`, and `InsertEtmV4Config`; `PerCpuConfiguration` is a `FlatHashMap<uint32_t, unique_ptr<Configuration>>`.
Integration: used by the ETM aux-data demultiplexer during initialization and finalization. Study note: this is a thin persistence layer, not a decoder.
