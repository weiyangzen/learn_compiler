# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid-mips64.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid-mips64.s`
Purpose: feature-gating check that `eretnc` is rejected on base `mips64`.
Important symbols/configuration: `not llvm-mc ... -mcpu=mips64`; checks standard “CPU feature not currently enabled”.
Dependencies/integration: revision gating for an r5 system instruction.
Risks: minimal coverage, single opcode.
Study notes: paired with similar tests for `mips64r2` and `mips64r3`.
