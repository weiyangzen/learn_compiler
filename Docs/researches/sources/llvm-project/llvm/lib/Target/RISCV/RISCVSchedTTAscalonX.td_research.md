# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedTTAscalonX.td

Source group: `group-006575-a0e5a8c46d97`
Grouped report: `Docs/researches/groups/group-006575-a0e5a8c46d97_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedTTAscalonX.td`
- Purpose: wide out-of-order scheduling model for TT Ascalon X, with extensive scalar, FP, and RVV coverage.
- Important symbols/configuration: `TTAscalonXModel` sets `IssueWidth=8`, `MicroOpBufferSize=256`, `LoadLatency=4`, `MispredictPenalty=14`, `CompleteModel=false`. Helper classes (`AscalonGetCyclesLMUL*`, `AscalonGetCyclesDivOrSqrt`, `AscalonGetCyclesVRGatherVV`, `AscalonGetCyclesStridedSegmented`) drive most vector timing. Resources are split into scalar FX pipes, FP pipes, LS pipes, and two vector pipes.
- Dependencies: heavily depends on shared RVV scheduler abstractions (`SchedMxList*`, `SchedSEWSet`, `LMULWriteResMX`, `LMULSEWWriteResMXSEW`, `LMULReadAdvance*`, etc.) and the standard RISC-V sched class namespace. Unlike P600/P800, its vector cost model is mostly formula-driven and relatively uniform.
- Integration role: provides one of the broadest RISC-V machine models in this subset, covering scalar ALU/bitmanip/FP, vector loads/stores, fixed-point, integer/FP vector arithmetic, narrowing/widening, reductions, mask ops, gather/compress, slides, and configuration instructions.
- Risks: comments say several supported extensions are still listed as unsupported because scheduling info is not added yet; `CompleteModel=false`; many vector classes are modeled by generic LMUL-scaled formulas, sometimes grouping distinct instructions under one worst-case schedule.
- Study notes: read this as a resource-rich vector model with simpler formulas than X60 or P600. The helper classes reveal the intended scaling rules, while the `defm` blocks mostly apply those rules consistently across RVV instruction families.
