# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineScheduler.cpp

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineScheduler.cpp`
- Purpose: PowerPC-specific scheduler strategy overrides for both pre-RA (`GenericScheduler`) and post-RA (`PostGenericScheduler`).
- Important symbols/config:
  - Hidden flags: `disable-ppc-sched-addi-load`, `ppc-postra-bias-addi`.
  - Helper `isADDIInstr`.
  - Pre-RA: `biasAddiLoadCandidate` prefers scheduling `ADDI/ADDI8` before loads in same boundary when generic heuristics have not decisively chosen otherwise.
  - Post-RA: `biasAddiCandidate` pushes ADDI earlier to avoid vector-resource stalls.
- Dependencies:
  - Relies on generic scheduler machinery: pressure tracking, latency/resource heuristics, cluster IDs, `SchedBoundary`.
- Integration role: mostly preserves generic scheduler behavior, then injects narrow PPC tie-breakers around address-generation instructions.
- Risks:
  - The PPC heuristic only runs after generic logic leaves `NodeOrder`/`NoCand`; subtle behavior changes depend on that ordering.
  - Reasons are overloaded (`Stall`, `NoCand`) to force preference, which may be non-obvious when debugging schedules.
- Study notes:
  - Pre-RA heuristic is explicitly motivated by hiding latency and anticipating RA-created true dependencies.
  - Post-RA heuristic is about ADDI competing with vector instructions for hardware issue bandwidth.
