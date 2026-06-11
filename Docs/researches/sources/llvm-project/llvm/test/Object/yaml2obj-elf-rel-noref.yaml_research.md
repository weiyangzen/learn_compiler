# Research: sources/llvm-project/llvm/test/Object/yaml2obj-elf-rel-noref.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/yaml2obj-elf-rel-noref.yaml`
Purpose: tests construction and printing of an ELF REL section whose relocation has no symbol reference. Important config is ARM ELF32 with `.rel.text` containing `R_ARM_V4BX` at offset `0xC` and no `Symbol` field, plus minimal `.text/.data/.bss/.ARM.attributes` symbols. Study note: the expected output prints `-` for the relocation target, which is the core behavior under test.
