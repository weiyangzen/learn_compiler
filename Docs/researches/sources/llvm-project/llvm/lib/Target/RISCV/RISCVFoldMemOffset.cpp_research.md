# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVFoldMemOffset.cpp

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVFoldMemOffset.cpp`
- Purpose: machine pass that tries to eliminate `ADDI` address-adjustment chains by folding the offset through simple arithmetic into later load/store immediates.
- Important symbols: `RISCVFoldMemOffset`, `foldOffset`, helper wrapper `FoldableOffset`.
- Dependencies: `MachineRegisterInfo`, machine opcode knowledge for `ADD`, `SH*ADD`, `ADD_UW` family, `SLLI`, and scalar/FP load/store opcodes with immediate offsets.
- Integration role: post-isel address simplifier that propagates one known offset through a small arithmetic graph and rewrites all foldable memory users if every use is acceptable.
- Risks: the analysis is intentionally conservative and bails on unsupported users or non-virtual regs. It refuses simple direct ADDI+mem cases because other optimizations should cover them. Visible bug in this snippet: `MadeChange` is never set to `true` after successful folding, so the pass may mutate MIR while reporting no change.
- Study notes: `foldOffset` is a forward dataflow over register uses, tracking each derived register’s contribution from the original `ADDI` immediate. It only succeeds if every encountered use stays within the supported arithmetic/load-store subset and final folded offsets remain 12-bit signed immediates.
