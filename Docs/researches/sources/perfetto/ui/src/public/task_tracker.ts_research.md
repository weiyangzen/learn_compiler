# Research: sources/perfetto/ui/src/public/task_tracker.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/task_tracker.ts`
- Purpose: observability interface for in-flight async work.
- Important symbols: `TaskInfo`, `TaskTracker.track`, `size`, `idle`, `tasks`.
- Integration role: makes background work visible for diagnostics and idle detection without owning scheduling itself.
- Risk/study note: tasks are opt-in; untracked async work remains invisible.
