# Research: sources/perfetto/ui/src/plugins/com.android.AndroidStartup/navigate.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidStartup/navigate.ts`
- Purpose: shared navigation helpers for startup-related jumps.
- Key symbols: `findMainThreadTrackUri()`, `scrollToTrackAndSelect()`.
- Dependencies: `Trace.currentWorkspace.flatTracks`, `trace.tracks.getTrack()`, `trace.scrollTo()`, `trace.selection.selectArea()`.
- Integration role: centralizes “find track by tagged track id” and “scroll plus area-select time range” behavior for both the startup details panel and auto-selection flow.
- Risks/study notes: `findMainThreadTrackUri()` only searches the current workspace tree, so hidden/unmounted tracks outside that tree are not found; `scrollToTrackAndSelect()` selects an area even when `tracksToSelect` is empty.
