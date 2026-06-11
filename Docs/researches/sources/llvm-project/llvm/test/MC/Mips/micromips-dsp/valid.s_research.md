# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/valid.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-dsp/valid.s`
- Purpose: large positive encoding suite for microMIPS DSP Release 6 instructions.
- Key config: microMIPS + DSP on `mips32r6`, `.set noat`.
- Important symbols: extensive ALU, accumulator, extract/insert, shift, compare, saturating arithmetic, and DSP control ops (`wrdsp`, `rddsp`, `mfhi/mflo/mthi/mtlo` with accumulators).
- Integration role: canonical acceptance/encoding inventory for the DSP subset.
- Risks/study notes: many encodings are near-duplicates distinguished only by accumulator/immediate fields, so this file is primarily about exact opcode-field coverage.
