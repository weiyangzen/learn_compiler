# Research: sources/perfetto/src/trace_processor/types/softirq_action.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/types/softirq_action.h`
- Purpose: compile-time lookup table of Linux softirq action names.
- Important symbols: `kActionNames[] = {"HI", "TIMER", ... , "RCU"}`.
- Dependencies/integration: header-only constant likely used by ftrace decoders or UI-friendly formatting.
- Risks/study notes: fixed array implies index-to-name contract; no bounds helper is provided here.
