# Research: sources/perfetto/ui/src/frontend/task_status.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/task_status.ts`
- Purpose: small status indicator that shows current app task count and a tooltip listing task labels/elapsed times.
- Key symbols: `formatElapsed()`, `TaskStatus`, `TaskStatusAttrs.app`.
- Dependencies/integration: consumes `app.taskTracker` from public API and renders `Tooltip`, `Icon`, `PopupPosition.Top`.
- Risks/study notes: tooltip only appears when `count > 0`; elapsed values are snapshots from tracker, so refresh cadence depends on outer redraws.
