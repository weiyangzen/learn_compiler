# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-neg-offset.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-neg-offset.s`
- Purpose: regression for decoding negative branch offsets in compressed/r6 microMIPS branch forms.
- Important symbols/config: assembles for `mips32r6` with `-mattr=micromips`, then disassembles `beqz16`, `b16`, and `balc` targeting `-4`.
- Integration/risk/study notes: emphasizes disassembler presentation of wrapped negative addresses rather than assembler diagnostics.
