# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/aarch64-sym-other.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/aarch64-sym-other.yaml`
Purpose: validates AArch64-specific `st_other` decoding. Important symbols are `foo1` and `foo2` with `Other: [ STO_AARCH64_VARIANT_PCS ]` plus a raw residual bit value; risk is losing architecture extension bits when generic visibility decoding runs.
