# Research: sources/perfetto/ui/src/components/sql_utils/thread.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/sql_utils/thread.ts`
- Purpose: loads thread metadata and produces thread/process display strings.
- Important symbols: `ThreadInfo`, `getThreadInfo()`, `getThreadName()`, `getFullThreadName()`.
- Dependencies/integration: queries `thread`, then optionally calls `getProcessInfo()` and `getProcessName()`.
- Risks/study notes: bulk use also suffers from per-row process lookups; `getFullThreadName()` simply concatenates thread and process names if process metadata exists.
