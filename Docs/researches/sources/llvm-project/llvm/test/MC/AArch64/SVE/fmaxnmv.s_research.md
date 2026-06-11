# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnmv.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnmv.s`
- Positive test for scalar-result reductions `fmaxnmv h/s/d`.
- Standard harness verifies encoding, disassembly, feature gating, and unknown decode behavior without extra `movprfx` positive cases because the diagnostics file documents incompatibility.
- Study note: result register class is part of the semantic contract; this file is a direct reference for that shape.
