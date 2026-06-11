# Research: sources/perfetto/src/trace_processor/importers/etm/storage_handle.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/storage_handle.h`
Purpose: declaration of the ETM payload helper and config-table flag enum. Important flags are `HAS_CYCLE_COUNT` and `TS_ENABLED`.
Integration: used throughout ETM code wherever generated rows need associated opaque config/blob payloads. Study note: the helper can be constructed from either full context or raw storage.
