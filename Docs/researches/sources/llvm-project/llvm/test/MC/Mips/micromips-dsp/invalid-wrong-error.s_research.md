# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/invalid-wrong-error.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/invalid-wrong-error.s`
- Purpose: regression test for DSP instructions that are rejected but historically produced misleading diagnostics.
- Key config: microMIPS + DSP on `mips32r6`.
- Important symbols: `wrdsp $5, 128` should report missing CPU feature; `wrdsp $5, -1` should report bad 7-bit unsigned immediate.
- Integration role: diagnostic-quality coverage for operand validation vs feature gating.
- Risks/study notes: the file is explicitly about error specificity, not acceptance.
