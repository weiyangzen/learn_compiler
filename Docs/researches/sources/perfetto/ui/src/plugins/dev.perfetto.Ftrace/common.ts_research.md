# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/common.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/common.ts`
- Purpose: shared Ftrace plugin types for persisted filter state and event-count metadata.
- Important symbols: `FtraceFilter`, `FtracePluginState`, `FtraceStat`.
- Dependencies: none.
- Integration role: schema contract between the Ftrace plugin store, explorer UI, and track filtering.
- Risks: comments indicate exclude-list semantics are intentional; consumers must invert checked-state correctly.
- Study notes: `cpuFilter` is also exclusion-based, not inclusion-based.
