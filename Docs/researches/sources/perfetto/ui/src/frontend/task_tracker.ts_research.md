# Research: sources/perfetto/ui/src/frontend/task_tracker.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/task_tracker.ts`
- Purpose: older frontend-local promise tracker used for progress messages and idle detection.
- Key symbols: `TaskTracker.trackPromise()`, `hasPendingTasks()`, `progressMessage()`, singleton export `taskTracker`.
- Dependencies/integration: used by `idle_detector.ts` and `trace_url_handler.ts` for legacy pending-task visibility.
- Risks/study notes: timing uses `new Date().getMilliseconds()`, which wraps every second and makes elapsed math incorrect across second boundaries; only first pending promise contributes to `progressMessage()`; this coexists with a newer tracker implementation, so there are two task-tracking systems.
