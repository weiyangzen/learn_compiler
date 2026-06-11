# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/SchedulerStatistics.h

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/SchedulerStatistics.h`
- Purpose: declares the scheduler statistics view.
- Important symbols: `BufferUsage` tracks live/max/cumulative slots, `IssueWidthPerCycle` is an ordered histogram, and `Usage` is indexed by processor-resource ID.
- Dependencies: `MCSubtargetInfo`, `View`, `SmallVector`, and `<map>`.
- Integration role: consumes both instruction events and buffer reservation/release callbacks, making it broader than views that only listen to instruction lifecycle transitions.
- Risks: load/store queues are tracked separately from generic buffered resources, so consumers extending event producers must preserve that contract.
- Study notes: `onCycleBegin()` increments `NumCycles`, while `onCycleEnd()` snapshots usage and resets `NumIssued`, matching the same begin/end cadence used by other stats views.
