# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64-relaxation.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64-relaxation.s`
More detailed RV64 relaxation/relocation suite covering near/far positive and negative targets for `c.bnez`, `c.beqz`, and `c.j`, with both disassembly and relocation checks. Integration role is linker-relaxation ABI coverage, especially selection among `R_RISCV_RVC_BRANCH`, `R_RISCV_BRANCH`, `R_RISCV_RVC_JUMP`, and `R_RISCV_JAL`.
