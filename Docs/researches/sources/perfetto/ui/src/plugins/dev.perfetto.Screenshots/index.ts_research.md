# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Screenshots/index.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Screenshots/index.ts`
- Purpose: plugin entrypoint that conditionally registers a screenshots track when `android_screenshots` has rows.
- Important symbols: plugin id `dev.perfetto.Screenshots`; `onTraceLoad` runs `INCLUDE PERFETTO MODULE android.screenshots` then `count()` query; fixed URI `/screenshots`.
- Dependencies: `Trace.engine.query`, `createScreenshotsTrack`, `TrackNode`, query-result decoder `NUM`.
- Integration role: adds the track renderer to `ctx.tracks` and inserts a sidebar/workspace node named `Screenshots` with `sortOrder: -60`.
- Risks: plugin only checks row count, not schema/module load errors; failed module include would surface through engine errors rather than guarded fallback.
