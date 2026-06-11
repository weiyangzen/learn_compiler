# Research: sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-arm-bad-imm.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-arm-bad-imm.s`
Purpose: rejects GNU `ldrd/strd` alias forms with invalid immediate range in ARM mode and notes Thumb2-only alternatives. Important symbols are `ldrd r0, [r0, #512]` and `strd r0, [r0, #512]`. Integration role is alias parser diagnostics and mode-aware candidate reporting.
