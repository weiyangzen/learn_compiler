# Research: sources/perfetto/ui/src/plugins/dev.perfetto.EntityStateResidency/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.EntityStateResidency/index.ts`
- Purpose: plugin that registers entity-state residency aggregation and creates counter tracks grouped under `POWER -> Entity Residency`.
- Important symbols:
  plugin dependency on `StandardGroupsPlugin`;
  `createAggregationTab(..., new EntityStateResidencySelectionAggregator(), 200)`;
  per-state counter track creation via `CounterTrack.createMaterialized`.
- Dependencies: TP module `android.entity_state_residency`, workspace `TrackNode`, track tags including `type: 'entity_state'`.
- Integration role: turns module-backed residency data into visible tracks and equips those tracks with the area aggregation above.
- Risks:
  URI construction uses raw entity/state names, which may contain characters awkward for URIs or dedupe expectations.
  all tracks for an entity share `yRangeSharingKey`, so bad grouping could distort scaling.
- Study notes: creates one summary group per entity and one leaf counter track per `(entity_name, state_name, track_id)`.
