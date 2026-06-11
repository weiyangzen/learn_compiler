# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/no-symbol-reloc.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/no-symbol-reloc.yaml`
Purpose: ensures relocations with no symbol or `Symbol: 0` are dumped without forcing a named symbol reference. Important section is `.rela.text` with two `R_X86_64_NONE` relocations; risk is wrongly inventing symbol names for null-symbol relocations.
