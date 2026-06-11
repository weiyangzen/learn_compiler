# Research: sources/llvm-project/llvm/test/Object/X86/yaml2obj-elf-x86-rel.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/X86/yaml2obj-elf-x86-rel.yaml`
Purpose: simple ELF32 i386 relocation test for `yaml2obj`. Important symbols/config are `.text`, global `main`, and one `R_386_32` relocation in `.rel.text`; integration is `yaml2obj` to `llvm-readobj -r`. Study note: this is the x86 analogue of several other architecture-specific relocation smoke tests.
