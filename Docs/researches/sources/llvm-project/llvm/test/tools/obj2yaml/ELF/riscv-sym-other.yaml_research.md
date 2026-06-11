# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/riscv-sym-other.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/riscv-sym-other.yaml`
Purpose: validates RISC-V-specific `st_other` decoding, parallel to the AArch64 test. Important symbols are `STO_RISCV_VARIANT_CC` plus residual raw bits; risk is architecture-specific other-bits being lost under generic visibility handling.
