# Research: sources/perfetto/ui/src/components/sql_utils/process.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/sql_utils/process.ts`
- Purpose: fetches process metadata and formats process display names.
- Important symbols: `ProcessInfo`, `getProcessInfo()`, `getProcessName()`, internal `getDisplayName()`.
- Dependencies/integration: queries `process` plus `android.process_metadata` and uses `fromNumNull()`.
- Risks/study notes: TODO acknowledges N+1 querying potential; display formatting is `name [pid]` when both are present, pid-only otherwise.
