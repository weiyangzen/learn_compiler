# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/null-section.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/null-section.yaml`
Purpose: validates when `SHT_NULL` sections are emitted: index 0 only if customized, always when they appear later, with either field form or raw zero `Content` depending on position. Important fields are `Flags`, `Link`, `Info`, `AddressAlign`, `EntSize`, `Address`, and `Size`; risk is losing explicit non-default metadata on the null section.
