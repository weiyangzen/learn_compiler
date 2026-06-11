# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsScheduleP5600.td

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsScheduleP5600.td`
- Purpose: complete scheduling model for the 32-bit P5600 core, including multi-queue issue behavior and tricky split-uop operations.
- Important symbols/config: `IssueWidth = 2`, `MicroOpBufferSize = 48`, `LoadLatency = 4`, `MispredictPenalty = 8`, `CompleteModel = 1`; resources are split into `P5600ALQ`, `P5600AGQ`, `P5600FPQ`, with pseudo-resources like `P5600CTISTD` to serialize split pipeline usage.
- Dependencies/integration: binds instruction classes to ALU/AL2/LDST/CTI/FPU/MSA/atomic resources; uses `SchedWriteVariant` for ALU-vs-AL2 selection and `WriteSequence` for cross-pipeline moves/load-store cases.
- Risks/study notes: comments call out approximations and “guesswork”, especially around `WriteSequence` aggregation and unsupported instructions. Good file to study for how LLVM models nontrivial in-order/out-of-order hybrids with resource sharing.
