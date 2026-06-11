# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceMetadata/index.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceMetadata/index.ts`
- Purpose: registers a “Clock Snapshots” slice track when `clock_snapshot` data exists and places it under the standard `SYSTEM` group.
- Important symbols: plugin id `dev.perfetto.TraceMetadata`; dependency on `StandardGroupsPlugin`; `SliceTrack.create` dataset over `clock_snapshot`; inline details panel with `Timestamp` and `Tree`.
- Dependencies: `clock_snapshot` table, `TrackNode`, `SourceDataset`, UI detail widgets.
- Integration role: exposes trace clock synchronization metadata as a navigable track rather than only table data.
- Risks: only checks `clock_snapshot` existence via a `limit 1` subquery; any schema mismatch later would fail at track construction. Details panel labels are mostly raw column names, reflecting low abstraction.
