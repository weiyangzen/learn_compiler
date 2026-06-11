# Research: sources/llvm-project/llvm/test/MC/Mips/cpsetup.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cpsetup.s`
Purpose: full functional test for `.cpsetup` and `.cpreturn` across O32, N32, and N64, including stack-save form, register-save form, local-label targets, `pic0` no-op behavior, and constant-expression save offsets. Important symbols/configuration: N32/N64 expand to GP setup using `GPREL16/SUB/HI16/LO16` relocations plus `sd/move` saves, while O32 intentionally does not show `__cerror`-based expansion in these checks; `.cpreturn` restores from stack or saved register. Integration role: this is the primary ABI reference for `.cpsetup`; risk is wrong relocation composition, wrong GP save/restore form, or failure to accept local labels and constant aliases.
