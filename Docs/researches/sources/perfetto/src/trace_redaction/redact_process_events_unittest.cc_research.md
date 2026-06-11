# Research: sources/perfetto/src/trace_redaction/redact_process_events_unittest.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/redact_process_events_unittest.cc`
- Purpose: unit-tests filtering and modification behavior for `task_newtask`, `sched_process_free`, `task_rename`, `print`, `suspend_resume`, and `sched_blocked_reason`.
- Coverage highlights: verifies hard preconditions (`package_uid`, `timeline`, non-null packet), tests both `ClearComms` and `ConnectedToPackage`, exercises rename pid permutations where pid may appear on outer event and/or inner task, and checks that dropped inner payloads leave outer events intact.
- Integration assumptions: uses `ProcessThreadTimeline` test fixtures with carefully chosen open/close events; several tests explicitly document invalid-but-useful timelines to stress edge behavior, especially around `sched_process_free` inclusive/exclusive semantics.
- Risks/study notes: tests encode current implementation details such as “event remains, inner message removed” and fixed suspend allowlist behavior; those would need updates if future transforms start deleting whole ftrace events earlier.
