# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/RetireControlUnitStatistics.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/RetireControlUnitStatistics.cpp`
- Purpose: reports retire throughput per cycle and ROB occupancy statistics.
- Important symbols: constructor picks `TotalROBEntries` from `MicroOpBufferSize` or `MCExtraProcessorInfo::ReorderBufferSize`; `onEvent()` increments in-use entries on dispatch by dispatched micro-op count and decrements on retire by descriptor `NumMicroOps`; `onCycleEnd()` bins retired-instruction histogram and updates occupancy maxima/averages.
- Dependencies: `HWInstructionDispatchedEvent`, `Instruction::getDesc().NumMicroOps`, `MCSchedModel`, `MCExtraProcessorInfo`, and `llvm::format`.
- Integration role: optional out-of-order statistics view enabled by `-retire-stats`.
- Risks: dispatch and retire use two different sources for micro-op count (`event.MicroOpcodes` vs descriptor `NumMicroOps`); correctness assumes they match model behavior. Average ROB usage truncates to `unsigned`.
- Study notes: the view treats ROB usage as a cycle-sampled occupancy measure, not as a precise time-weighted queue model.
