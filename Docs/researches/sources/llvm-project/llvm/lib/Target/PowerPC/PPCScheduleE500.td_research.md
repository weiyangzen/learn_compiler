# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleE500.td

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleE500.td`
- Purpose: defines legacy itinerary-based scheduling for Freescale e500 and wraps it in `PPCE500Model`.
- Important symbols/config: `E500_*` `FuncUnit`s model dispatch, simple ALUs, branch, multiply/divide, and LSU; `E500_*_Bypass` model GPR/CR/divide forwarding; `PPCE500Itineraries` maps `IIC_*` classes to `InstrStage`, operand cycles, bypasses, and occasional micro-op counts.
- Dependencies/integration: depends on preexisting `IIC_*` itinerary classes from the PPC backend; `PPCE500Model` is selected through subtarget CPU scheduling data and used by the machine scheduler/cost heuristics.
- Risks/study notes: `CompleteModel = 0` means partial modeling; comments note optimistic/default latencies and variability (`IntDivW`, `LMW`, compare latencies), so consumers should treat these as heuristics, not exact hardware timing.
