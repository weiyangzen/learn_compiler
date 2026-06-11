# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeTasks/track.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeTasks/track.ts`
- Purpose: per-thread slice track for `chrome_tasks`.
- Important symbols: `createChromeTasksThreadTrack(trace, uri, utid)`, dataset source `chrome_tasks`, filter `{col: 'utid', eq: utid}`, details panel `ChromeTasksDetailsPanel`.
- Dependencies/integration: simple adapter from queryable task table to `SliceTrack`.
- Risks/study notes: assumes `chrome_tasks` exposes `id`, `ts`, `dur`, `name`, `utid` in stable form from the included module.
