# Research: sources/lttng-tools/src/bin/lttng-sessiond/action-executor.cpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/action-executor.cpp`
- Purpose: implements the asynchronous trigger action executor thread used by sessiond notifications/triggers.
- Important symbols: `action_executor` owns a bounded work queue (`MAX_QUEUED_WORK_COUNT`), thread handle, and notification thread handle; `action_work_item` snapshots trigger execution context plus flattened `subitems`; per-action handlers implement `notify`, `start-session`, `stop-session`, `rotate-session`, `snapshot-session`; `add_action_to_subitem_array()` recursively flattens list actions and samples session ids at enqueue time.
- Dependencies: command layer (`cmd_*`), session lookup/locking, notification thread/client list APIs, URCU, LTTng trigger/action/evaluation internals, and `lttng_thread`.
- Integration role: decouples event notification arrival from side-effecting action execution, while preserving enqueue-time context so later session renames/replacements do not redirect actions to the wrong object.
- Risks: queue overflow drops work with `ACTION_EXECUTOR_STATUS_OVERFLOW`; actions are skipped if the trigger is unregistered or the sampled session no longer exists; there is a deliberate race-tolerant design around sampled session ids and later validation. The executor can discard queued work on destroy.
- Study notes: the core design point is “flatten + snapshot context at enqueue, validate again at execution”. The ordering comments around session list lock vs session references are important for avoiding teardown/unpublish races.
