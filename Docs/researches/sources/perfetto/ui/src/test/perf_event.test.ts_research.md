# Research: sources/perfetto/ui/src/test/perf_event.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/perf_event.test.ts`
- Purpose: Ensures perf-event callstack tracks render and can be expanded for both process and thread callstack groups.
- Important symbols/config: Serial suite; opens `surfaceflinger 558`, then expands `Process callstacks` and `Thread 558 callstacks`.
- Dependencies/integration/risk: Exercises callstack grouping presentation over trace-derived names; sensitive to track naming and fixture structure.
