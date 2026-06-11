# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlslb.s`
Purpose: positive encoding coverage for `fmlslb` vector and lane forms, plus legal unpredicated `movprfx` sequences. It verifies SVE2/SME acceptance and unknown fallback without SVE2. Integration role is opcode regression coverage for lower-half subtract-long fused multiply. Study note: the examples mirror `fmlalb.s` almost exactly except for opcode bytes, which is useful for comparative study.
