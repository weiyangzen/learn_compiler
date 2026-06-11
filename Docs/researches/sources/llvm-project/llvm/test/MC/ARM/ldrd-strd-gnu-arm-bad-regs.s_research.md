# Research: sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-arm-bad-regs.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-arm-bad-regs.s`
Purpose: negative ARM-mode coverage for invalid GNU `ldrd/strd` register choices such as `r12` or odd `r1` as the implicit first register. Important symbols are the four invalid instructions under `.arm`. Integration role is alias expansion legality for ARM doubleword loads/stores.
