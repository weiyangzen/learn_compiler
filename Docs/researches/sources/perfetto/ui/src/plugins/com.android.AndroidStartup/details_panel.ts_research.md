# Research: sources/perfetto/ui/src/plugins/com.android.AndroidStartup/details_panel.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidStartup/details_panel.ts`
- Purpose: custom details panel for Android startup slices with package/type metadata and a “Go to process” action.
- Key symbols: `StartupDetailsPanel`, `StartupInfo`, `load()`, `goToProcess()`.
- Dependencies: `ProcessThreadGroupsPlugin`, `findMainThreadTrackUri()`, `scrollToTrackAndSelect()`, `DetailsShell`, `Tree`, `Timestamp`, `DurationWidget`.
- Integration role: enriches startup track selections with main-thread lookup so users can jump from startup summary to process/thread tracks.
- Risks/study notes: relies on selection rows being enriched with `name`, `startup_type`, and `upid` fields from the dataset; main-thread track ID is looked up on load with a separate query.
