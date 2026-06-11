# Research: sources/perfetto/ui/src/components/tracks/slice_track_unittest.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/tracks/slice_track_unittest.ts`
- Purpose: regression tests for `generateRenderQuery()`.
- Important symbols/config: covers minimal schema, full schema passthrough, no `dur/depth`, auto-depth via `internal_layout(ts, dur)`, and nullable duration via `COALESCE(dur, -1)`.
- Dependencies: `SourceDataset`, query type markers `LONG`, `LONG_NULL`, `NUM`.
- Integration role: protects the SQL normalization contract that `SliceTrack` and `createMaterialized()` depend on.
- Risks: tests assert exact SQL string ordering, so harmless column reorderings will break them. They do not exercise runtime querying, only string generation.
- Study notes: the visible intended output order is schema-driven plus synthesized columns, not a canonical fixed projection independent of schema insertion order.
