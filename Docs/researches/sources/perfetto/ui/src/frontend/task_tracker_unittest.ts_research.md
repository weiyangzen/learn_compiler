# Research: sources/perfetto/ui/src/frontend/task_tracker_unittest.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/task_tracker_unittest.ts`
- Purpose: tests the legacy frontend `TaskTracker`.
- Key symbols: checks empty state, pending detection, and `progressMessage()` format.
- Dependencies/integration: only exercises old tracker API.
- Risks/study notes: does not expose the `Date.getMilliseconds()` elapsed bug because it only checks `0s` immediately after start.
