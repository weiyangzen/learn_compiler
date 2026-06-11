# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_reloc_set.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_reloc_set.s`
Purpose: validates `R_RISCV_SET32/16/8/6` relocations. Object `foo` is backpatched with its own address in multiple widths, making this a direct test of “set immediate data to symbol value” relocation behavior.
