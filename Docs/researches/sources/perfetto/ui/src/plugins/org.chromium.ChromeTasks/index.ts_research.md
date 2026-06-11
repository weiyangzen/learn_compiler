# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeTasks/index.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeTasks/index.ts`
- Purpose: plugin that enumerates relevant Chrome task threads and creates one track per `utid`.
- Important symbols/config: query over `chrome_tasks`, ranking expressions for process/thread ordering, `group = new TrackNode({name: 'Chrome Tasks', isSummary: true})`, per-thread URI `org.chromium.ChromeTasks#thread.<utid>`.
- Dependencies/integration: depends on stdlib module `chrome.tasks`, `createChromeTasksThreadTrack`, `TrackNode`, and typed parsers like `STR_NULL`/`LONG_NULL`.
- Risks/study notes: `ctx.defaultWorkspace.addChildInOrder(group)` is called inside the loop, so the same group may be re-added repeatedly unless workspace logic deduplicates it. Ranking SQL is the key piece controlling visual ordering.
