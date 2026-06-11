# Research: sources/perfetto/ui/src/frontend/task_tracker/task_tracker.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/task_tracker/task_tracker.ts`
- Purpose: newer generic task observability implementation backing the public task tracker API.
- Key symbols: `TaskTrackerImpl.track()`, `size`, `idle`, `hasPendingTasks()`, `tasks`; internal `pending: Set<TaskEntry>`.
- Dependencies/integration: implements `public/task_tracker` interfaces, uses `performance.now()`, and is surfaced in UI via `TaskStatus` and idle detection through `AppImpl.instance.taskTracker`.
- Risks/study notes: tracker is opt-in only; callers must wrap promises themselves; `.finally().catch(() => {})` avoids unhandled rejection on the tracking side while preserving original promise behavior.
