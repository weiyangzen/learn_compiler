# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-strd.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-strd.s`
Purpose: rejects `strd` when a data register operand is `sp`, which is outside the allowed register class. All three addressing forms are tested. Integration role is operand-class validation for Thumb doubleword stores.
