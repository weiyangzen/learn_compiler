# Research: sources/llvm-project/llvm/test/MC/ARM/invalid-special-reg.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/invalid-special-reg.s`
Purpose: rejects invalid special register names/fields in `msr`. Important symbols are `apsr_c`, `cpsr_w`, `cpsr_cc`, and `xpsr_c`, all with `r0` sources. Integration role is special-register name parsing and architectural legality checks.
