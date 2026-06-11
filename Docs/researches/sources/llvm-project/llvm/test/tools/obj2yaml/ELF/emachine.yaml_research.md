# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/emachine.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/emachine.yaml`
Purpose: validates ELF header `Machine` dumping for unknown numeric values, known enum values, and omission when `EM_NONE`. This is a simple header-normalization test, with risk around default suppression and enum lookup.
