# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_riscv64_got_plt_reloc.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_riscv64_got_plt_reloc.s`
Purpose: riscv64 version of the GOT/PLT test, run with and without relaxation. The structure mirrors the 32-bit file but uses `ld` and 64-bit GOT entry checks, so it also guards relaxer interaction with GOT/PLT sequences.
