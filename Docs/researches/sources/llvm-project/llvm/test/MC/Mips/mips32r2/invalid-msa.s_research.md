# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-msa.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-msa.s`
Negative feature-gating test for MSA vector instructions and `$w` registers under `mips32r2` without MSA enabled. It covers integer vector logic, FP vector conversions/classification, fills, population-count-style ops, and move-like vector instructions; study it as the visible boundary between base MIPS32r2 and later SIMD support.
