# Research: sources/perfetto/ui/src/plugins/com.android.AndroidDesktopMode/index.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidDesktopMode/index.ts`
- Purpose: plugin exposing Android desktop mode windows as a materialized slice track plus an explicit command to pin it.
- Key symbols: `TRACK_NAME`, `TRACK_URI`, `onTraceLoad()`, `addSimpleTrack()`.
- Dependencies/integration: includes SQL module `android.desktop_mode`, registers `SliceTrack` from `SourceDataset`, and adds a `TrackNode` on command.
- Risks/study notes: package-name resolution does a UID modulo mapping and excludes UID 1000; track is registered on load but only pinned when commanded.
