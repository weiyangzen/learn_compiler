# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG5.td

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG5.td`
- Purpose: itinerary plus `SchedMachineModel` for G5/970, giving the older class-based tables a top-level issue/load/mispredict configuration.
- Important symbols/config: dual scalar FP pipes, vector units, many 64-bit classes (`IntDivD`, `LD`, `STD`, `LDARX`, `STDCX`); `G5Model` sets `IssueWidth = 4`, `LoadLatency = 3`, `MispredictPenalty = 16`.
- Dependencies/integration: combines legacy `InstrItinData` with a machine model object consumed by the scheduler and instruction-cost code.
- Risks/study notes: comments mark some entries as incomplete (`SLBIA`, `ISYNC` “needs work”); `CompleteModel = 0` confirms this is still partial despite the `SchedMachineModel` wrapper.
