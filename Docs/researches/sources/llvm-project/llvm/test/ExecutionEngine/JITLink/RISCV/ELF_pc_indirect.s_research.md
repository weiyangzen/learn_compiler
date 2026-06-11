# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_pc_indirect.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_pc_indirect.s`
Purpose: PIC/small-model relocation suite for RISC-V. It covers `%pcrel_hi/%pcrel_lo`, store-form LO12, manual `R_RISCV_CALL`, and `R_RISCV_CALL_PLT` against `internal_func`, showing how JITLink patches AUIPC/JALR pairs. Study note: good reference for RISC-V paired-relocation semantics.
