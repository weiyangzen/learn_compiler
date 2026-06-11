# Research: sources/llvm-project/llvm/test/MC/AMDGPU/elf-lds.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/elf-lds.s`
Purpose: positive object-file test for `.amdgpu_lds` symbols, their layout/alignment, and relocations from text references. Important symbols are `test_kernel`, `lds0`..`lds4`, with relocations using `@abs32@lo` and FileCheck assertions over `.rel.text` plus symbol-table entries in section `0xFF00`. Dependencies are assembler symbol handling, LDS allocation ordering, relocation emission, ELF symbol typing, and `llvm-readobj -r --syms`. Integration role: validates that LDS pseudo-symbols participate correctly in codegen-visible relocation and symbol metadata. Risks/study notes: `lds3` intentionally remains unreferenced/non-global and must not appear; the checked `Value` fields reflect placement/alignment behavior worth preserving.
