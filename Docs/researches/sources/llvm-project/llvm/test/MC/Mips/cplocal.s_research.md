# Research: sources/llvm-project/llvm/test/MC/Mips/cplocal.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cplocal.s`
Purpose: tests `.cplocal` interaction with `jal foo` in N32/N64 PIC and non-PIC modes. Important symbols/configuration: with PIC, the call lowers to `lw/ld $25, %call16(foo)($4)` plus `jalr $25`; without PIC, it remains `jal foo`. Integration role: covers alternate call lowering when GP already lives in an arbitrary register; risk is ignoring `.cplocal` and using default `$gp` logic.
