# Research: sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-parse-errors.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-parse-errors.s`
Purpose: parse-time negative test proving `mov r0, =0x101` is not a valid pseudo form. Important symbols are `.text`, label `bar`, and the bad token `=` after `mov`. Integration role is front-end syntax rejection, separate from object-layout errors.
