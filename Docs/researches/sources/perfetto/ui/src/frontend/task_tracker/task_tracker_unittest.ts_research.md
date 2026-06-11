# Research: sources/perfetto/ui/src/frontend/task_tracker/task_tracker_unittest.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/task_tracker/task_tracker_unittest.ts`
- Purpose: tests the newer `TaskTrackerImpl`.
- Key symbols: verifies idle/size/tasks defaults, passthrough return value, resolve/reject cleanup, default label, multi-promise tracking.
- Dependencies/integration: uses `defer()` helper and microtask waits to observe `.finally()` cleanup.
- Risks/study notes: tests cover core lifecycle well but not UI integration or redraw timing.
