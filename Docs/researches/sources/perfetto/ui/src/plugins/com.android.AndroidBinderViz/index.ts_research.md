# Research: sources/perfetto/ui/src/plugins/com.android.AndroidBinderViz/index.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidBinderViz/index.ts`
- Purpose: plugin that creates breakdown tracks for binder client/server transaction counts and opens binder-aware details panels.
- Key symbols: `createBinderTransactionTrack()`, `BreakdownTracks`, `BreakdownTrackAggType.COUNT`, `sliceIdColumn`.
- Dependencies/integration: depends on shared `BreakdownTracks` component and `BinderSliceDetailsPanel`; adds resulting tracks to default workspace.
- Risks/study notes: aggregation is built from SQL string fragments for client/server perspectives; `sortTracks: false` preserves backend-provided order.
