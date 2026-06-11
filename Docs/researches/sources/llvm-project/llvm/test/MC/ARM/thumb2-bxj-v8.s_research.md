# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-bxj-v8.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-bxj-v8.s`
Purpose: checks ARMv8-A Thumb availability of `bxj sp`, and that earlier profiles either reject the instruction or specifically diagnose `sp` as unpredictable. Dependencies are multiple triples with `UNDEF` and `ARM_MODE` prefixes. Risk: mixes feature gating and operand-validity diagnostics, so matcher priority matters.
