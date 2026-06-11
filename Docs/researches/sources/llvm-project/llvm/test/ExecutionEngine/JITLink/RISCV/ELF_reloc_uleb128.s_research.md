# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_reloc_uleb128.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_reloc_uleb128.s`
Purpose: checks ULEB128 relocation composition using `R_RISCV_SET_ULEB128` and `R_RISCV_SUB_ULEB128`. The ULEB payload following two NOPs should encode `foo+129 - (foo+1) = 0x180`, and `jitlink-check` confirms that final byte sequence.
