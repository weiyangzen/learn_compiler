# Research: sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-sp.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldrd-strd-gnu-sp.s`
Purpose: regression for architecture-version-specific GNU alias legality when the implicit second register becomes `sp`. Important configuration compares `armv7a` vs `armv8a` in both ARM and Thumb; symbols are `ldrd r12, [r0, #32]` and `strd r12, [r0, #32]`. Integration role is version-aware alias expansion and register-pair rules.
