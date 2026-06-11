# Research: sources/perfetto/ui/src/plugins/com.android.OomAdjScoreViz/index.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.OomAdjScoreViz/index.ts`
Purpose: plugin for visualizing Android OOM-adjuster bucket concurrency and per-process score tracks over a chosen time span. Important symbols/config: static table names `TBL_INTERVALS`/`TBL_COUNT`, `TimeSpanSchema` for optional explicit bounds, `onTraceLoad` setup query creating/replacing Perfetto tables, command `com.android.visualizeOomAdjScore`, query builders `getConcurrencyTrackQuery`, `getProcessesQuery`, `getOomScoreTrackQuery`. Dependencies: `android.oom_adjuster` and `intervals.overlap` stdlib modules, `CounterTrack`, workspace `TrackNode`, `zod`, selection-window utilities, `TimeSpan`. Integration role: normalizes OOM interval lifetimes against process lifetimes, then lets users pin per-bucket concurrency and child per-process score tracks. Risks/study notes: bucket names are interpolated directly into SQL; command can explode into many pinned tracks if many buckets/processes overlap the window; static tables persist for the trace session and are recreated on load, not per command.
