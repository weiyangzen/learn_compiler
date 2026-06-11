# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/TimelineView.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/TimelineView.cpp`
- Purpose: records per-instruction lifecycle timing and renders both a cycle-by-cycle timeline and averaged wait-time breakdowns.
- Important symbols: constructor sizes `Timeline`, `WaitTime`, and `UsedBuffer`; `onReservedBuffers()` records the smallest associated buffered resource for each source instruction; `onEvent()` fills `CycleDispatched/Ready/Issued/Executed/Retired`, updates aggregated wait-time components on retirement, and tracks `LastCycle`; `printTimelineViewEntry()` emits `D`, `=`, `e`, `E`, `-`, `R`; `printAverageWaitTimes()` aggregates per-source and total wait metrics; `toJSON()` exports the lifecycle tuples.
- Dependencies: `InstructionView`, `MCSchedModel`, `formatted_raw_ostream`, and event sequencing from the backend pipeline.
- Integration role: optional visualization view enabled by `-timeline`, useful for understanding queue wait versus execution versus retire lag.
- Risks: retirement past `timeline-max-cycles` leaves `CycleRetired` at zero and truncates output; JSON stops at the first such truncated entry. Buffer-color heuristics depend on `UsedBuffer` being populated by reservation callbacks for the corresponding instruction.
- Study notes: wait-time column `[2]` isolates scheduler-queue time after operands are ready, which is the cleanest built-in signal of pure resource contention.
