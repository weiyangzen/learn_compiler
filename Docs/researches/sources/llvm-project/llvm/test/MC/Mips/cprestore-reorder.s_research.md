# Research: sources/llvm-project/llvm/test/MC/Mips/cprestore-reorder.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cprestore-reorder.s`
Purpose: same GP-save/restore coverage as the prior file, but with `.set reorder` restored after `.cpload`. Important symbols/configuration: expected generated code is essentially the same for PIC O32 and microMIPS, and again absent in non-PIC or N32/N64 cases. Integration role: ensures reorder mode does not suppress or duplicate `.cprestore` expansion; risk is schedule-sensitive divergence from the `noreorder` path.
