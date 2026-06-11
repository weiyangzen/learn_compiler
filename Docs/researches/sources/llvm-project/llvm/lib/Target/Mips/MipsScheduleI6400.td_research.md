# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsScheduleI6400.td

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsScheduleI6400.td`
- Purpose: specialized schedule model for I6400, replacing the generic single-issue assumptions with a dual-issue, partially modeled machine.
- Important symbols/config: `MipsI6400Model` has `IssueWidth = 2`, `LoadLatency = 3`, `MispredictPenalty = 8`, `CompleteModel = 0`; `UnsupportedFeatures` explicitly excludes microMIPS, MIPS16, DSP, CRC, EVA, non-R6 modes, and Cavium extensions.
- Dependencies/integration: defines CPU-specific resources (`I6400IssueLSU`, `I6400IssueALU0/1`, `I6400MDU`, `I6400FPU*`, `I6400Atomic`) and remaps many scalar/FPU/MSA/atomic opcodes onto them; intended for the machine scheduler when this CPU is selected.
- Risks/study notes: incomplete model status means uncovered instructions may fall back elsewhere; several mappings are broad and mix scalar MIPS + MSA + FP. Compare unsupported feature list with subtarget feature gating to understand exactly when this schedule is valid.
