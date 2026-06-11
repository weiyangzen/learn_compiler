# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid-mips64r2.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid-mips64r2.s`
Minimal negative test that `dsbh` and `dshd` are still unavailable under `mips32r5` despite the `mips64` object format. This guards against accidental widening of CPU features via triple choice.
