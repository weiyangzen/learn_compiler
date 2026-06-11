# Research: sources/perfetto/ui/src/components/sql_utils/thread_state.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/sql_utils/thread_state.ts`
- Purpose: translates and loads `thread_state` rows into a richer UI-friendly structure.
- Important symbols: `translateState()`, `ThreadState`, `getThreadStateFromConstraints()`, `getThreadState()`, kernel-state translation map.
- Dependencies/integration: joins `thread_state` to `sched` on `(utid, ts)`, uses `constraintsToQuerySuffix()`, and enriches rows with `getThreadInfo()`.
- Risks/study notes: unknown state codes fall back imperfectly through the translation path; row enrichment is N+1; wakeup/context metadata is surfaced but not normalized beyond basic numeric conversions.
