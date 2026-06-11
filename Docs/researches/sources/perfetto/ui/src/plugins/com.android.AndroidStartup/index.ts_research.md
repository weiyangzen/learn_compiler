# Research: sources/perfetto/ui/src/plugins/com.android.AndroidStartup/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidStartup/index.ts`
- Purpose: startup plugin entrypoint that registers startup summary/breakdown tracks, optional optimization child track, and route-driven auto-navigation to a process main thread.
- Key symbols: `STARTUP_TRACK_URI`, `BREAKDOWN_TRACK_URI`, `StartupArgs`, `getStartupArgsFromRouteArgs()`, static `onActivate()`, `selectStartupMainThread()`.
- Dependencies: `SliceTrack.createMaterialized`, stdlib modules `android.startup.startups` and `android.startup.startup_breakdowns`, `ProcessThreadGroupsPlugin`, `StartupDetailsPanel`, `optimizationsTrack()`.
- Integration role: makes startup analysis first-class in the workspace and supports deep-link-like route args for auto-selection.
- Risks/study notes: `startupArgs` is module-global mutable state set at activation time; route args permit package/startup targeting but all filtering is plain SQL string interpolation; selection of the main thread waits on `ctx.onTraceReady`.
