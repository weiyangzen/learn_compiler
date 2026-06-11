# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleE500mc.td

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleE500mc.td`
- Purpose: itinerary model for the newer e500mc core, extending e500 with explicit FP resources and a more detailed complex fixed-point path.
- Important symbols/config: adds `E500mc_FPU_0`, `E500mc_CFX_0`, and `E500mc_CFX_DivBypass`; introduces `E500mc_FPR_Bypass`; expands coverage for FP loads/stores and FP arithmetic/divide itineraries.
- Dependencies/integration: same itinerary framework as e500, but tuned to `PPCE500mcModel`; intended to drive scheduling and instruction cost selection when the subtarget CPU is e500mc.
- Risks/study notes: still an incomplete model (`CompleteModel = 0`); divide and FP latencies are long and highly specific, while load latency in the `SchedMachineModel` remains an optimistic fallback overridden by itinerary operand cycles.
