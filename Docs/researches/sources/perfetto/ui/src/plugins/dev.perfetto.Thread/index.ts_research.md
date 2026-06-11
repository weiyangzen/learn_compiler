# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Thread/index.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Thread/index.ts`
- Purpose: trace metadata plugin that loads thread/process maps and registers workspace track-filter criteria for process/thread IDs.
- Important symbols: `listThreads`, `listProcesses`, plugin id `dev.perfetto.Thread`, `getThreadMap()`.
- Dependencies: SQL tables `thread` and `process`; decoders `LONG/LONG_NULL/NUM/STR/STR_NULL`; `assertExists`.
- Integration role: supplies thread/process descriptors to dependent plugins and enables track filtering via `track.tags?.upid` / `track.tags?.utid`.
- Risks: filter option labels use `[upid] procName` / `[utid] threadName`; if tags are missing on tracks, those tracks become unfilterable. `getThreadMap()` throws if called before `onTraceLoad` completed.
