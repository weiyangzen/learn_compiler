# Research: sources/perfetto/ui/src/core/flow_manager.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/flow_manager.ts`
- Purpose: manages flow arrows/connections for selected slices or selected areas, including query generation, focus cycling, and async-track depth correction.
- Important symbols: feature flag `SHOW_INDIRECT_PRECEDING_FLOWS_FLAG`; `FlowManager.queryFlowEvents()`; `sliceSelected()` and `areaSelected()` SQL builders; focus state `_focusedFlowIdLeft/_Right`; `findAnotherFlowExcept()`.
- Dependencies/integration: uses `Engine`, `TrackManager`, `SelectionManager`, `featureFlags`, `asSliceSqlId`, query-result decoders, and `experimental_slice_layout` for async-track layout depth repair.
- Risks/study notes: visible typo in license comment (“may not use size file”); `updateFlows()` appears to clear connected flows in the non-area branch after already handling `track_event`, likely wiping slice-selected flows; SQL is built via string interpolation with selected IDs/timestamps; async-track fixup is intentionally described as a hack pending TracksV2.
