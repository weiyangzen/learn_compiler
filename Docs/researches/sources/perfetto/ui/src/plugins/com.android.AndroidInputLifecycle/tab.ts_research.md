# Research: sources/perfetto/ui/src/plugins/com.android.AndroidInputLifecycle/tab.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidInputLifecycle/tab.ts`
- Purpose: Mithril tab component rendering lifecycle rows as a grid with visibility toggles, pinning toggles, latency cells, and navigation anchors.
- Key symbols: `AndroidInputLifecycleTabAttrs`, `AndroidInputLifecycleTab`, `isRowPinned()`, `togglePinning()`, `renderCell()`.
- Dependencies: Perfetto grid widgets, `DurationWidget`, `Checkbox`, `EmptyState`, `DetailsShell`, `Spinner`, `TrackPinningManager`, and `Trace.selection.selectTrackEvent`.
- Integration role: purely presentational layer for `InputChainRow`; translates row fields like `durReader`, `deltaDispatch`, `navFrame` into UI and user actions.
- Risks/study notes: “Pin” means every `allTrackUris` entry must already be pinned; missing durations show `-`; navigation does not switch the current tab, so users stay in the lifecycle panel while selection changes.
