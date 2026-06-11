# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/crel-section.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/crel-section.yaml`
Purpose: tests `SHT_CREL` relocation decoding into structured relocations, including signed addends and symbol resolution, plus a bad-`sh_entsize` error path. Important fields are `Link`, `Info`, and `Relocations` with `Offset`, `Symbol`, `Type`, `Addend`; risk is LEB128 decoding failure and correct treatment of empty dynamic relocation sections.
