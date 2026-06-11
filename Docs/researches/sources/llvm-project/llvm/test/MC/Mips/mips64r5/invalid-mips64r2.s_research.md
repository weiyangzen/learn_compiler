# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid-mips64r2.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid-mips64r2.s`
Purpose: same `eretnc` negative test, but against `mips64r2`.
Important symbols/configuration: `-mcpu=mips64r2`.
Dependencies/integration: confirms feature remains unavailable before r5.
Risks: single-case only.
Study notes: isolates ISA revision boundary cleanly.
