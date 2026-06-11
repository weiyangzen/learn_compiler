# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-add-sub.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-add-sub.s`
Purpose: minimal scalar integer `add` and `sub` coverage in AdvSIMD scalar form. Important symbols are `d`-register operands only; config is just `+neon`. Integration role is a tiny smoke test ensuring scalar vector-register arithmetic is recognized separately from general-purpose integer `add/sub`; risk is extremely narrow coverage and no half/word scalar forms. Study note: because the file is so small, it mainly documents opcode presence rather than full semantic space.
