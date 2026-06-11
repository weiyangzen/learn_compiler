# Research: sources/llvm-project/llvm/test/MC/Mips/cprestore-noreorder-noat.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cprestore-noreorder-noat.s`
Purpose: exercises `.cprestore` under `.set noreorder` and `.set noat`, especially large offsets. Important symbols/configuration: the first case with offset `8` must not spuriously error, while the second with offset `65536` errors in O32 because synthesizing the store would need `$at`; N32/N64 do not produce the same failure, and object checks ensure no stray `sw $gp,...` is emitted in the covered N32/N64 outputs. Integration role: guards the edge where delayed GP-save insertion collides with register-policy constraints; risk is hidden `$at` use or silent store insertion.
