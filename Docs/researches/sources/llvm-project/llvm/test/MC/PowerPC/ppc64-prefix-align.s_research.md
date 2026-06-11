# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-prefix-align.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-prefix-align.s`
Purpose: verifies that 8-byte prefixed instructions never cross 64-byte boundaries; assembler must insert a 4-byte `nop` when needed. Important symbols are `LAB1` and `LAB2`, which exercise label placement both on the prefixed instruction line and before a forced alignment point. Integration role: layout policy test for prefixed instruction fragments and branch target stability. Risk/study note: comments document exact byte offsets; any padding policy change will ripple through many checks.
