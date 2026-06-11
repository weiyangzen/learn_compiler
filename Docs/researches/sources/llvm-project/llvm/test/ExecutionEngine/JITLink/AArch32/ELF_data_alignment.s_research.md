# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_data_alignment.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_data_alignment.s`
Purpose: AArch32 JITLink data-layout test for unaligned consecutive string objects in `.rodata`. Important symbols are `Lstr.H1/H2/H3`, checked both in object bytes and JIT memory reads; integration covers `llvm-objdump`, JITLink graph dumps, and `jitlink-check`. Risk: this catches silent misalignment/load-width bugs in block/symbol slicing.
