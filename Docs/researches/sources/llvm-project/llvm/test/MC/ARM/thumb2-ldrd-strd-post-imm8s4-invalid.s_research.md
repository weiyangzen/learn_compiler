# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrd-strd-post-imm8s4-invalid.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrd-strd-post-imm8s4-invalid.s`
Purpose: rejects post-indexed `ldrd/strd` offsets that are not scaled-by-4 values in Thumbv8. Important examples are `#2` and `#-2`, both invalid. Integration role is operand-shape enforcement for doubleword memory ops.
