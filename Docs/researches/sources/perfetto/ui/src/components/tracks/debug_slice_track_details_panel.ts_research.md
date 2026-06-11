# Research: sources/perfetto/ui/src/components/tracks/debug_slice_track_details_panel.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/tracks/debug_slice_track_details_panel.ts`
- Purpose: details panel for rows shown in debug slice tracks, including raw projected columns and best-effort links back to canonical `thread_state` or `slice` rows.
- Important symbols: `RAW_PREFIX`, `DebugSliceTrackDetailsPanel`, `maybeLoadThreadState()`, `maybeLoadSlice()`, `renderDetailsSection()`, `renderArgsSection()`.
- Dependencies/integration: expects debug slice tables shaped by `debug_tracks.ts`, uses `getThreadState()`, `getSlice()`, `getArgs()`, `SqlRef`, `threadStateRef()`, and `sliceRef()`.
- Risks/study notes: projection detection is heuristic and can misidentify rows if ids/timestamps/track ids happen to line up; `load()` pulls `SELECT *` for the selected id and then scans `raw_`-prefixed columns.
