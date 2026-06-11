# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/ResourcePressureView.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/ResourcePressureView.cpp`
- Purpose: observes issue events to accumulate average processor-resource usage per instruction and per iteration.
- Important symbols: constructor filters sched-model resources down to leaf units (no groups, no zero-unit resources), builds `Resource2VecIndex`, and prepopulates `CommonResourceUsage`; `onEvent()` records per-instruction and aggregate `ReleaseAtCycles`; `printResourcePressurePerIter()` and `printResourcePressurePerInst()` emit aligned tables; `toJSON()` exports sparse nonzero usages.
- Dependencies: `InstructionView`, `MCSchedModel`, `HWInstructionIssuedEvent`, `ReleaseAtCycles`, `ResourceRef`, `formatted_raw_ostream`, and `llvm::countr_zero`.
- Integration role: one of llvm-mca’s default views; works in both instruction-table and normal simulation modes.
- Risks: `Executions` is inferred from `LastInstructionIdx / Source.size() + 1`; if no dispatch/issue events occurred, averages may be misleading. Text emission in `printResourcePressurePerInst()` flushes and clears the buffer each row, unlike most other views.
- Study notes: the data structure is intentionally sparse at the per-instruction level, with sorted insertion by `ResourceIdx` to preserve column order.
