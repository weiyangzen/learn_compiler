# Research: sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/index.ts`
- Purpose: main heap-profile plugin that materializes a unified event table, discovers heap profile types, creates per-process tracks, auto-selects a default profile, and registers area-selection flamegraph tabs.
- Important symbols:
  `EVENT_TABLE_NAME = 'heap_profile_events'`;
  plugin state schema keyed by `ProfileType`;
  `createHeapProfileTable`, `getHeapTypes`, `addProcessTracks`, `selectHeapProfile`, `traceHasTimelineData`.
- Dependencies: `ProcessThreadGroupsPlugin`, SQL view/table helpers, flamegraph state schema, feature flag registration, selection APIs, `HeapProfileFlamegraphDetailsPanel`.
- Integration role: orchestrator for all heap-profile timeline and flamegraph behavior.
- Risks:
  state schema uses `z.record(z.enum(ProfileType), ...)`; this depends on runtime enum behavior and migration defaults.
  created per-type views are indexed only by incrementing `typeIdx`, not type name.
  default selection behavior branches on a feature flag and presence/absence of timeline data, which may surprise callers.
- Study notes: unified table merges zero-duration Java heap-graph snapshots with duration-based heap-profile slices; non-graph profiles register area-selection tabs, while Java heap graphs are track-event selections.
