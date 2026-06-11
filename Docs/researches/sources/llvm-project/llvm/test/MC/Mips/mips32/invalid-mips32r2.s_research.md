# Research: sources/llvm-project/llvm/test/MC/Mips/mips32/invalid-mips32r2.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32/invalid-mips32r2.s`
Negative feature-gating coverage for instructions beyond plain MIPS32: long FP conversions, `di/ei`, indexed FP memory, fused FP ops, `mfhc1/mthc1`, `pause`, rotate/sign-extend/byte-swap helpers, and `ext/ins`. The file uses the generic “instruction requires a CPU feature not currently enabled” check almost everywhere, so it primarily validates feature tables and parser routing rather than distinct diagnostics; risk is that one wording change breaks many lines.
