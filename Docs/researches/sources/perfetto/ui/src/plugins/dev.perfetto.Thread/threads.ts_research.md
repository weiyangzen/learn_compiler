# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Thread/threads.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Thread/threads.ts`
- Purpose: shared descriptor types for thread/process metadata.
- Important symbols: `ThreadDesc`, `ThreadMap`, `ProcessDesc`, `ProcessMap`.
- Integration role: imported by `Thread` plugin and any plugin needing typed thread maps.
- Study note: IDs use `number` for UI keys (`utid/upid`) and `bigint` for OS IDs (`tid/pid`), matching trace processor value ranges.
