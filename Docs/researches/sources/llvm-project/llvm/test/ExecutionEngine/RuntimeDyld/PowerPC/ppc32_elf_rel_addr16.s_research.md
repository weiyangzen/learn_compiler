# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/ppc32_elf_rel_addr16.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/ppc32_elf_rel_addr16.s`
Purpose: PPC32 RuntimeDyld test for split absolute-address relocations via `elements@ha` / `elements@l`. Function `lookup` indexes into global array `elements`, and checks assert the high/low 16-bit pieces of the symbol address. Integration role: classic PPC high-adjusted / low relocation handling. Risk: only data-address formation.
