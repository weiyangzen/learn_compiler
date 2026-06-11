# Research: sources/perfetto/ui/src/plugins/com.android.AndroidDmabuf/index.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidDmabuf/index.ts`
- Purpose: plugin that registers per-process/per-thread and global dmabuf memory tracks.
- Key symbols: plugin dependencies on process/group/TP track plugins, `addGlobalCounter()`, `addGlobalAllocs()`.
- Dependencies/integration: includes SQL module `android.memory.dmabuf`, uses `CounterTrack`, `TraceProcessorCounterTrack`, slice-track factory, and inserts nodes into process/thread or standard memory groups.
- Risks/study notes: per-entity tracks are created by iterating all distinct `upid/utid` rows, which can scale with trace size; global track discovery assumes specific `track.type` values.
