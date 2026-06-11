# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsScheduleGeneric.td

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsScheduleGeneric.td`
- Purpose: defines the generic MIPS `SchedMachineModel` (`MipsGenericModel`) and a broad fallback instruction scheduling map across classic MIPS, MIPS16e, microMIPS, MIPS64, DSP, MSA, FPU, COP0/COP2, and post-RA atomic pseudos.
- Important symbols/config: `IssueWidth = 1`, `LoadLatency = 2`, `MispredictPenalty = 4`, `HighLatency = 37`, `CompleteModel = 1`, `PostRAScheduler = 1`; resources are organized by pipeline families such as `GenericALU`, `GenericMDU`, `GenericLDST`, `GenericFPQ`, `GenericDSP`, `GenericAtomic`.
- Dependencies/integration: pure TableGen schedule data; binds large opcode sets and regex families to `SchedWriteRes` via `InstRW`, so the MIPS backend scheduler and hazard logic can reason about latency/resource use even for many ISA extensions.
- Risks/study notes: this file is intentionally synthetic and heavily regex/list driven; comments admit estimates and temporary checks (`FullInstRWOverlapCheck`, `FIXME`s, guessed worst-case divide latencies). Study it as the baseline model and compare specialized CPU files against it to see what they override.
