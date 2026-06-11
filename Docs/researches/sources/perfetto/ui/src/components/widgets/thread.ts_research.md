# Research: sources/perfetto/ui/src/components/widgets/thread.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/thread.ts`
- Purpose: thread reference widgetry and SQL ID renderer registration for thread rows.
- Important symbols: `showThreadDetailsMenuItem`, `threadRefMenuItems`, `renderThreadRef`, and final `sqlIdRegistry['thread'] = createSqlIdRefRenderer(...)`.
- Dependencies/integration: integrates clipboard actions, ephemeral tabs, `ThreadDetailsTab`, `getThreadInfo`, `getThreadName`, and SQL-ref rendering infrastructure.
- Risks/study notes: `showThreadDetailsMenuItem` redundantly checks `trace === undefined` though type is non-optional; menu content is partly async-safe by capturing `name` before `onclick`.
