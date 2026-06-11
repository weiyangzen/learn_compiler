# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVRedundantCopyElimination.cpp

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVRedundantCopyElimination.cpp`
- Purpose/integration: post-RA pass that removes redundant materialization of branch-proven values in blocks entered from conditional branches.
- Key symbols/config: `RISCVRedundantCopyElimination`, `getRequiredProperties().setNoVRegs()`, helpers `guaranteesZeroRegInBlock()` and `guaranteesRegEqualsImmInBlock()`, stat `NumCopiesRemoved`.
- Core logic/deps: for single-predecessor blocks whose predecessor ends in analyzable conditional branches, removes either `COPY x0` or immediate materializations (`ADDI rd,x0,imm`, `QC_LI`) when branch semantics already guarantee the compared register has that value on entry. Uses `TargetInstrInfo::analyzeBranch`, `MachineRegisterInfo`, and kill/live-in repair.
- Risks/study notes: only handles simple two-successor predecessor patterns and immediate compare forms explicitly listed. After erasing copies it must clear kills on the branch and through the target block prefix; liveness maintenance is the main subtlety.
