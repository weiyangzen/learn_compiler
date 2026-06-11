# Research: sources/llvm-project/llvm/test/MC/Mips/double-expand.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/double-expand.s`
Purpose: ensures reassembling emitted assembly does not double-expand pseudos that already printed in lowered form. Important symbols/configuration: `bnez $2, foo` should keep exactly one inserted `nop`, and `.cprestore 16` plus `jal foo` should keep a single call expansion and a single `lw $gp, 16($sp)` reload. Integration role: round-trip stability test for textual asm output from the integrated assembler; risk is duplicated delay-slot NOPs or repeated GP-reload expansion on a second pass.
