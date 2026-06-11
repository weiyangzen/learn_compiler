# Research: sources/llvm-project/llvm/unittests/MI/LiveIntervalTest.cpp

Source group: `group-007252-a0565779aa0d`
Grouped report: `Docs/researches/groups/group-007252-a0565779aa0d_research.md`

## `sources/llvm-project/llvm/unittests/MI/LiveIntervalTest.cpp`
- Purpose: unit-test `LiveIntervals` and `LiveVariables` update logic after MIR mutations such as instruction moves, bundling, block splits, and interval repair.
- Important symbols: `initLLVM()`, `createTargetMachine()` (AMDGPU target), `parseMIR()`, generic `TestPassT<AnalysisType>`, helpers `getMI`, `testHandleMove`, `testHandleMoveIntoNewBundle`, `testSplitAt`, `checkRegUnitInterference`, and wrappers `liveIntervalTest` / `liveVariablesTest`.
- Dependencies: MIR parser, `MachineFunctionPass`, `LiveIntervals`, `LiveVariables`, `SlotIndexes`, `MachineBasicBlock::splitAt`, bundling utilities, and `RegisterCoalescer` internals via `CoalescerPair`.
- Integration role: this is a mutation-heavy regression suite around CodeGen liveness maintenance APIs; it validates that analysis-preserving updates keep machine verification correct without recomputing whole analyses.
- Risks: target availability gates all tests; many cases depend on AMDGPU subregister behavior and exact MIR syntax; several tests manually flip `undef` bits or remove/insert map entries, so they are tightly coupled to scheduler/parser/update invariants.
- Study notes: the file is organized as a reusable MIR-test harness plus many focused regressions (`Move*`, `Bundle*`, `SplitAt*`, `RepairIntervals`, `AdjacentIntervals`, `LiveThroughSegments`, `recomputeForSingleDefVirtReg_*`); useful entry points for understanding incremental liveness repair are `LIS.handleMove`, `LIS.handleMoveIntoNewBundle`, and `LIS.repairIntervalsInRange`.
