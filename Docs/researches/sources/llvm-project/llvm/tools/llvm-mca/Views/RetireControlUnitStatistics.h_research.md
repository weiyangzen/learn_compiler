# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/RetireControlUnitStatistics.h

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/RetireControlUnitStatistics.h`
- Purpose: declares the retire-control-unit statistics view.
- Important symbols: `RetiredPerCycle` histogram and counters for retired instructions, cycles, total ROB size, current entries, max entries, and cumulative entries.
- Dependencies: `MCSchedule.h`, `View`, and `<map>`.
- Integration role: text-only reporting hook under llvm-mca’s hardware-stats options.
- Risks: `isSerializable()` is false, so JSON output does not include retire stats even when the view is active.
- Study notes: header examples show the intended interpretation: retirement width distribution plus ROB fullness.
