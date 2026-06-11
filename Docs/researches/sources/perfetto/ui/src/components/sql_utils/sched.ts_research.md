# Research: sources/perfetto/ui/src/components/sql_utils/sched.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/sql_utils/sched.ts`
- Purpose: loads `sched` rows into typed objects and optionally recovers wakeup provenance.
- Important symbols: `Sched`, `SchedWakeupInfo`, `getSchedFromConstraints()`, `getSched()`, `getSchedWakeupInfo()`.
- Dependencies/integration: joins `sched` against `thread_state`, pulls thread metadata via `getThreadInfo()`, and asks `getThreadState()` for waker details.
- Risks/study notes: each row awaits `getThreadInfo()`, so bulk calls can be expensive; wakeup inference intentionally excludes interrupt-context wakeups because CPU recovery is unreliable there.
