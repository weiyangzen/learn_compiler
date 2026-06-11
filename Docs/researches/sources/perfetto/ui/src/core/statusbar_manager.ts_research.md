# Research: sources/perfetto/ui/src/core/statusbar_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/statusbar_manager.ts`
- Purpose: simple status bar item registry.
- Important symbols/config: `registerItem`, `statusBarItems`.
- Dependencies/integration: exposed on `TraceImpl` as trace-scoped statusbar state.
- Risks/study notes: no disposal/removal path yet; comments explicitly say it is not meant for multi-plugin concurrent use.
