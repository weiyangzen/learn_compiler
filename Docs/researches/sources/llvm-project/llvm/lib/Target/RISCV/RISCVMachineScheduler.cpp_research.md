# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineScheduler.cpp

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineScheduler.cpp`
- Purpose: custom pre-RA machine scheduler strategy for RISC-V, extending `GenericScheduler` with `vsetvli`-aware heuristics.
- Important symbols: `RISCVPreRAMachineSchedStrategy::tryCandidate`, `getVSETVLIInfo`, `tryVSETVLIInfo`, `schedNode`, and the tracked boundary states `TopInfo`/`BottomInfo`.
- Dependencies/config: depends on `RISCVVSETVLIInfoAnalysis`, `RISCVII::hasSEWOp`, `VSETVLIInfo::isCompatible`, live intervals from scheduler context, and subtarget flag `enableVsetvliSchedHeuristic()`.
- Integration role: biases scheduling toward adjacent instructions with compatible RVV configuration requirements, aiming to reduce extra `vsetvli` traffic without rewriting the full generic scheduler.
- Risks/study notes: the file intentionally copies much of `GenericScheduler::tryCandidate`, so upstream scheduler changes can drift; the custom heuristic only runs when earlier generic reasons did not already choose a stronger candidate.
