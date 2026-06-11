# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/counter_tracks.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/counter_tracks.ts`
- Purpose: declarative schema map from trace-processor counter `type` strings to grouping, default mode, unit, and optional rich description.
- Important symbols: `COUNTER_TRACK_SCHEMAS`; local `CounterTrackTypeSchema` with `topLevelGroup`, `group`, `shareYAxis`, `mode`, `unit`, `description`.
- Dependencies: `YMode`, track grouping types from `types.ts`, Mithril type for descriptions.
- Integration role: `TraceProcessorTrackPlugin.addCounters()` uses this table to decide which counter tracks to surface and where to place them.
- Risks: contains duplicate entries (`ion`, `ion_change`) with conflicting groups/top-level groups; later `Map` creation in plugin means the last duplicate silently wins. Also uses top-level groups `'PROCESS'` and `'THREAD'`, which are outside `StandardGroups` but supported by plugin-local grouping logic.
