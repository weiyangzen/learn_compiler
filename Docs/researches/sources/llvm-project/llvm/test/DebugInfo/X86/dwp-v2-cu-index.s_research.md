# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v2-cu-index.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v2-cu-index.s`
Purpose: positive parser/dumper test for pre-standard GCC/DebugFission `.debug_cu_index` version 2. The file hand-builds a single-row matrix over seven section kinds (`INFO`, `ABBREV`, `LINE`, `LOC`, `STR_OFFSETS`, `MACINFO`, `MACRO`) and checks the printed column names and ranges. Dependency is dwarfdump’s old package-index schema support. Study note: this is schema coverage more than semantic unit decoding.
