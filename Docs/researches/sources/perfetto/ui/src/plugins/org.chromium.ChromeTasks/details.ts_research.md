# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeTasks/details.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeTasks/details.ts`
- Purpose: SQL-schema-driven details panel for `chrome_tasks` rows.
- Important symbols: `ChromeTasksDetailsPanel`, `Details` schema fields for task name, timing, process/thread refs, and slice ref.
- Dependencies/integration: uses the generic `Details` widget and common layout shell.
- Risks/study notes: minimal glue code; behavior mostly comes from the shared details framework.
