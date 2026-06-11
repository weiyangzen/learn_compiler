# Research: sources/llvm-project/llvm/test/MC/ARM/thumb1-relax.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax.s`
Purpose: collects multiple Thumb1 fixup range/alignment failure cases for `ldr`, `b`, `bne`, and `adr`. Key symbols are `Lhere`, `Lmisaligned`, `Lfar1`, and `Lfar2`, with `.space` and `.balign` crafting both out-of-range and misaligned PC-relative offsets. Study note: this is a good map of Thumb1 immediate-addressing constraints enforced at assembly time.
