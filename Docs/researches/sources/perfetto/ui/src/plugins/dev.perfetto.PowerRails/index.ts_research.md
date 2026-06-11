# Research: sources/perfetto/ui/src/plugins/dev.perfetto.PowerRails/index.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.PowerRails/index.ts`
Purpose: detect Android power rail metadata, create grouped counter tracks, and attach an area-selection aggregation tab for power counters. Important symbols are plugin `id`, dependency on `StandardGroupsPlugin`, `addPowerRailCounterTracks()`, and use of `CounterTrack.createMaterialized()` with `value / 1000.0` conversion from `uJ` to `mJ`. Dependencies: aggregation adapter, counter track component, workspace `TrackNode`, and SQL module `android.power_rails`. Integration role: adds a “Power Rails” summary group under the standard POWER section, optionally nested by subsystem, and tags tracks as `type: 'power_rails'` for selection aggregation. Risks/study notes: grouping keys on `subsystem_name`; missing/empty subsystem names fall back to top-level placement. Units assume raw counter values are cumulative energy in microjoules.
