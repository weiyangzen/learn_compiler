# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/miscellaneous-fp8-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/miscellaneous-fp8-diagnostics.s`
Purpose: large negative suite for assorted FP8 conversions and `fscale`. Important mnemonics are `bf1cvtl`, `bf1cvtl2`, `bf2cvtl`, `bf2cvtl2`, `f1cvtl`, `f1cvtl2`, `f2cvtl`, `f2cvtl2`, `fcvtn`, `fcvtn2`, and `fscale`; failures focus on wrong element widths and operand kinds. Dependencies/integration: `llvm-mc -mattr=+fp8`. Risks/study notes: this file effectively specifies valid operand shapes by negation.
