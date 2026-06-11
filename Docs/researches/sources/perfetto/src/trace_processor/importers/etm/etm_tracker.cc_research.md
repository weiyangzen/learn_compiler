# Research: sources/perfetto/src/trace_processor/importers/etm/etm_tracker.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/etm_tracker.cc`
Purpose: persists ETM sessions, chunks, and per-CPU configuration rows into trace storage. `AddSessionData` writes chunk rows and blob payloads; `InsertEtmV4Config` translates OpenCSD config objects into table rows plus stored config payloads; `Finalize` initializes `TargetMemory`.
Integration: storage-owning coordinator for the ETM importer pipeline. Risks/study notes: `row.max_speculation_depth` is assigned twice; config/chunk set IDs are derived from current row counts, so ordering assumptions matter.
