# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-dsp.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-dsp.s`
Large negative suite for DSP extension opcodes while only plain `mips32r2` is enabled; it spans packed arithmetic, accumulator forms (`$ac0`..`$ac3`), special extract/insert, and DSP-specific loads/ALU operations. The uniform expected diagnostic makes it a pure feature-toggle regression test; the risk is maintenance noise because the list is exhaustive and heavily duplicated by operand family.
