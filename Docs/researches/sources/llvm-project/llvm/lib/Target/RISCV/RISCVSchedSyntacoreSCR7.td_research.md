# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSyntacoreSCR7.td

Source group: `group-006575-a0e5a8c46d97`
Grouped report: `Docs/researches/groups/group-006575-a0e5a8c46d97_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSyntacoreSCR7.td`
- Purpose: scheduling model for Syntacore SCR7, an out-of-order dual-issue RV64 core with scalar FP and scalar crypto/bitmanip support but no vector scheduling yet.
- Important symbols/configuration: `SyntacoreSCR7Model` sets `IssueWidth=2`, `MicroOpBufferSize=36`, `LoadLatency=3`, `MispredictPenalty=9`, `CompleteModel=0`. Multiclasses organize the model into integer pipeline, memory, atomics, FPU, and unsupported/read-advance blocks. The concrete instantiation defines two integer reservation stations (`SCR7_ALU_MUL_IS`, `SCR7_ALU_DIV_IS`), separate `SCR7_MUL`/`SCR7_DIV`, a 16-entry LSU, and an 8-entry FPU issue station.
- Dependencies: uses shared sched write/read names plus local multiclasses for reuse. Scalar crypto scheduling relies on write/read classes like `WriteBREV8`, `WritePACK`, `WriteXPERM`, so it also depends on those instruction classes existing elsewhere in the RISC-V backend.
- Integration role: captures an OoO resource topology rather than just latencies: integer ALU, pipelined multiplier, non-pipelined divider, LSU, FP ALU/FMA/divsqrt are all modeled as separate reservation/execute resources. This matters for machine scheduling on a superscalar backend.
- Risks: explicit `FIXME` says V and Zkn scheduling is missing; unsupported feature list is narrower than older cores but still excludes vector and several extensions. No bypass modeling beyond generic zero read-advances, so forwarding detail is absent.
- Study notes: the key architectural idea is the split between issue-station resources and execution-unit resources. Unlike the in-order files, this one is trying to express contention and queueing for an OoO scheduler.
