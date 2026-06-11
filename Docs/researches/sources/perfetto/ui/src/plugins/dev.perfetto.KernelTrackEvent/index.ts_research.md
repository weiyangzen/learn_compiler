# Research: sources/perfetto/ui/src/plugins/dev.perfetto.KernelTrackEvent/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.KernelTrackEvent/index.ts`
- Purpose: discovers “kernel_trackevent_*” trace-processor tracks and places them under process/thread/CPU/kernel workspace groups as counter or slice tracks.
- Important symbols:
  plugin id `dev.perfetto.KernelTrackEvent`;
  `addTracks`, `getTrackName`, `getOrCreateParentTrackNode`;
  summary node `Kernel track events` for custom-scoped tracks.
- Dependencies: `ProcessThreadGroupsPlugin`, `StandardGroupsPlugin`, `TraceProcessorTrackPlugin`, TP counter/slice track factories.
- Integration role: generic renderer for convention-based kernel trackevent tables emitted from ftrace-derived data.
- Risks:
  track classification is encoded by explicit `track.type` string list and `isCounter` check; new types must be added manually.
  `getTrackName` appends pid/tid/cpu/scope to names, which can create duplicated or awkward labels if source names already include them.
- Study notes: exactly one scope dimension is expected per row (`utid`, `upid`, `cpu`, or custom `scope`); process/thread tracks get sort order `20`, others `0`.
