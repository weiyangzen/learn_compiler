# Research: sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-bad-inst.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-bad-inst.s`
Purpose: generic negative test for too-few-operands and wrong register classes on `ldrd/strd` in both Thumb and ARM. Important symbols are empty `strd/ldrd`, single-operand versions, and invalid `s0` operands. Integration role is baseline matcher rejection for these mnemonics.
