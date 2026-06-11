# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVPushPopOptimizer.cpp

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVPushPopOptimizer.cpp`
- Purpose/integration: post-frame-lowering `MachineFunctionPass` that folds `CM_POP`/`QC_CM_POP` followed by `PseudoRET` into `POPRET`/`POPRETZ`.
- Key symbols/config: `RISCVPushPopOpt`, `isPop()`, `getPopRetOpcode()`, `usePopRet()`, `adjustRetVal()`. Enabled only when subtarget has `Zcmp` or vendor `Xqccmp`.
- Core logic/deps: `adjustRetVal()` reverse-scans the epilogue, tracking `ModifiedRegUnits` and `UsedRegUnits`, to see whether the return value is just `a0 <- x0`; if so it removes the copy and chooses the zero-return popret form. `usePopRet()` rebuilds the fused opcode and preserves variable implicit uses/defs from the POP.
- Risks/study notes: assumes the RET is the only terminator and POP immediately precedes it. The epilogue scan is deliberately narrow; any intervening `a0` use/def blocks optimization. Implicit operand copying is important because register lists are chosen later during frame lowering.
