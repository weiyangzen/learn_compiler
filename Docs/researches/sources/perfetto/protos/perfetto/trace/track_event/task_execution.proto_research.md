# Research: sources/perfetto/protos/perfetto/trace/track_event/task_execution.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/task_execution.proto`
Purpose: identifies where a task was posted from. Important symbol: `TaskExecution.posted_from_iid`. Integration role: optional `TrackEvent.task_execution`. Risks/study: it relies on interned `SourceLocation` data rather than inline strings.
