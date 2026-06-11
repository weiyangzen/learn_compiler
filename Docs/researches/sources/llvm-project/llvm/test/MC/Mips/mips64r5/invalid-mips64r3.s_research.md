# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid-mips64r3.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid-mips64r3.s`
Purpose: same `eretnc` rejection for `mips64r3`.
Important symbols/configuration: `-mcpu=mips64r3`.
Dependencies/integration: feature gating continuity.
Risks: same as the other `eretnc` tests.
Study notes: these three files collectively specify minimum revision for `eretnc`.
