# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLog/logs_track.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/logs_track.ts`
- Purpose: track-renderer factory for summary, per-process, and per-thread Android log tracks plus their lightweight details panels.
- Key symbols: `PRIO_TO_COLOR`, `LOGS_SQL`, `LOGS_SCHEMA`, `makeDetailsPanel()`, `createAndroidLogTrack()`, `createPerProcessLogTrack()`, `createPerThreadLogTrack()`.
- Dependencies: `SliceTrack`, `SourceDataset`, color helpers, `DetailsShell`, `Timestamp`, `Spinner`.
- Integration role: projects `android_logs` into instant-event slice tracks, assigning synthetic depth from priority and loading message/thread metadata lazily in details panels.
- Risks/study notes: details-panel async queries mutate local variables and depend on redraws elsewhere; `rootTableName: 'android_logs'` is only set for per-thread tracks; all events are rendered as fixed-width boxes rather than duration slices.
