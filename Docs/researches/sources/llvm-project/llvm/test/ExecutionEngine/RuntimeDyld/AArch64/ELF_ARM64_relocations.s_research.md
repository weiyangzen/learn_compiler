# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_relocations.s`
Purpose: broad ELF/AArch64 RuntimeDyld relocation suite. It covers absolute MOVW chunk relocations, load/store low-12 relocations of multiple widths, `ADRP` page-high and `ADD` low-12, absolute data relocations (`ABS16/32/64`), and PC-relative data relocations in `k`/`r`. Integration role: main instruction/data relocation coverage for AArch64 RuntimeDyld. Risk: dense instruction-encoding checks make it sensitive to assembler output conventions.
