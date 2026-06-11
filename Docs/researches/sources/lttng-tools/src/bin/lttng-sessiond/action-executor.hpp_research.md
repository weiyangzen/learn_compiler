# Research: sources/lttng-tools/src/bin/lttng-sessiond/action-executor.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/action-executor.hpp`
- Purpose: exposes the opaque action executor type and the enqueue/create/destroy API.
- Important symbols: `action_executor_status` distinguishes success, overflow, generic error, and invalid input; `action_executor_enqueue_trigger()` explicitly transfers ownership of `evaluation` and acquires refs on `trigger` and client list.
- Dependencies: forward declarations only, keeping the implementation private.
- Integration role: narrow API surface for the notification subsystem to schedule trigger execution without depending on queue internals.
- Risks and study notes: ownership transfer of `evaluation` on both success and failure is easy to misuse; callers must not access it after enqueue returns.
