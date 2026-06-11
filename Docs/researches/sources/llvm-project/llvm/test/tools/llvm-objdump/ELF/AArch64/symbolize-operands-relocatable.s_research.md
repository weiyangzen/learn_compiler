# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/symbolize-operands-relocatable.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/symbolize-operands-relocatable.s`
- Purpose: Relocatable AArch64 test exercising branch-label synthesis together with explicit relocation printing for `bl`, `adr`, `adrp/add`, and `ldr` forms. It distinguishes global `fn2` from local `.Lfn2` and private `.Lfn3`.
- Dependencies/integration/risk/study notes: Important symbols are `fn1`, `fn2`, `.Lfn2`, `.Lfn3`; important relocations include `R_AARCH64_CALL26`, `ADR_PREL_LO21`, `LD_PREL_LO19`, `ADR_PREL_PG_HI21`, and `ADD_ABS_LO12_NC`. This is one of the best study files in the set for objdump’s coexistence of symbolic operands and raw relocation annotations.
