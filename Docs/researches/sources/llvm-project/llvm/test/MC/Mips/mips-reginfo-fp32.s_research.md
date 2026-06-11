# Research: sources/llvm-project/llvm/test/MC/Mips/mips-reginfo-fp32.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-reginfo-fp32.s`
- Purpose/coverage: verifies `.reginfo` contents for ELF32 MIPS when FP register usage comes from FP32-style instruction operands; comments annotate which FPRs are read/written.
- Integration/risk/study notes: integration is object metadata generation rather than textual assembly; the packed hex payload implicitly encodes used GPRs and FP mask state, so this is a regression test for backend register-usage accounting.
