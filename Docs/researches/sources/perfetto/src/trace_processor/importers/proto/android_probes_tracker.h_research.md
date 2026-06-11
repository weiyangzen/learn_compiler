# Research: sources/perfetto/src/trace_processor/importers/proto/android_probes_tracker.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_tracker.h`
- Purpose: stores Android probes descriptor/state lookup tables for packages, power rails, energy consumers, and entity states.
- Key API: dedupe package insertion, session/index→`TrackId` power rail lookup, energy consumer descriptor lookup/set, entity state descriptor lookup/set.
- Dependencies/integration: uses `TraceStorage` for `StringId` interning when synthesizing combined entity-state names.
- Risks/study notes: most behavior is inline; repeated descriptors are ignored; power rail tracks are session-scoped and sparse-vector indexed.
