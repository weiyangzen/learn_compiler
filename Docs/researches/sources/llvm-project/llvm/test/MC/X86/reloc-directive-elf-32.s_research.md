# Research: sources/llvm-project/llvm/test/MC/X86/reloc-directive-elf-32.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/reloc-directive-elf-32.s`
Purpose: comprehensive ELF32 `.reloc` test, including named X86 relocations, BFD aliases, symbol/addend printing, and the fact that `Elf32_Rel` stores no addend in section contents. Important symbols: `.reloc .+2, R_386_NONE, .data`, `foo+4`, and hex check that `.data` remains zeroed. Integration role: relocation-directive parser/writer coverage; risk is wrong relocation kind mapping or mistakenly applying addends into data.
