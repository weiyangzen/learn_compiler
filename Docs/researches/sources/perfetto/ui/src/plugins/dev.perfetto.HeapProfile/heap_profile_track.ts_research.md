# Research: sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/heap_profile_track.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/heap_profile_track.ts`
- Purpose: track factory for heap-profile timeline slices that open the flamegraph details panel.
- Important symbols: `createHeapProfileTrack(...)`.
- Dependencies: `SliceTrack`, `SourceDataset`, `profileDescriptor`, `HeapProfileFlamegraphDetailsPanel`, `FlamegraphState`.
- Integration role: renderer used by `HeapProfile/index.ts` for each `(upid, profile type)` track.
- Risks:
  colorizer hashes on `slice.ts.toString()`, so colors are time-derived rather than type-derived.
  state is externally managed and passed back through callbacks; wrong sharing could couple unrelated panels.
- Study notes: dataset is filtered by `upid` over a per-type table/view; details panel computes `tsEnd` as `row.ts + row.dur`.
