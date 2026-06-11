# Research: sources/perfetto/src/trace_processor/types/task_state.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/types/task_state.h`
- Purpose: declares `TaskState`, a normalized representation for scheduler task states across incompatible kernel raw bit layouts.
- Important symbols: `ParsedFlag` enum, `TaskStateStr`, factories, `ToString`, `ToRawStateOnlyForSystraceConversions`, `ParsedForTesting`.
- Dependencies/integration: key abstraction for sched/ftrace decoding; comments document handled kernel ranges `[4.14, ...)`, `[4.8,4.14)`, and older assumed-as-4.4.
- Risks/study notes: numeric enum values are explicitly internal and must not be confused with raw kernel bitmasks.
