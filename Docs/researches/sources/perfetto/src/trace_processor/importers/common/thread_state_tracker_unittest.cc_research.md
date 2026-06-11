# Research: sources/perfetto/src/trace_processor/importers/common/thread_state_tracker_unittest.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/thread_state_tracker_unittest.cc`
Tests sched-switch, waking, blocked-reason, idle-thread suppression, forced migration, spurious/complex wakeup patterns, and CPU assignment in running states. Integration role is regression protection for a delicate temporal state machine. Study note: helper assertions encode key invariants, especially that only running states carry `ucpu` and blocked/runnable states do not.
