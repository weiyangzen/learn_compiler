# Research: sources/perfetto/ui/src/public/trace.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/trace.ts`
- Purpose: full trace-scoped public API, extending `App` with engine, timeline, tracks, selection, workspace, status bar, minimap, search, and trace file access.
- Important symbols: `Trace`, `TraceAttrs`, `scrollTo`, `mountStore`, `getTraceFile`, `loadingErrors`, `trash`, `onTraceReady`.
- Integration role: main entry point passed into `onTraceLoad()` and widely injected through the UI.
- Risk/study note: very large interface; plugin compatibility depends on this surface remaining coherent.
