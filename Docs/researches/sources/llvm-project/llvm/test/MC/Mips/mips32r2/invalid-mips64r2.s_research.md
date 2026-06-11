# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-mips64r2.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-mips64r2.s`
Minimal rejection test for `dsbh` and `dshd` when assembling as `mips32r2` on a `mips64` triple. It exists to pin one common misconfiguration boundary: 64-bit target format is not enough to enable MIPS64r2 instructions.
