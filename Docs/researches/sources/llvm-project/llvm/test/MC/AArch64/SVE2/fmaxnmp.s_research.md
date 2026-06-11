# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxnmp.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxnmp.s`
Purpose: positive tests for `fmaxnmp` encodings on `.h/.s/.d` plus legal `movprfx` pairings. Dependencies and integration role match the other predicated FP arithmetic tests: verify encode/decode, feature gating, and MOVPRFX acceptance. Risk is small sample size but adequate opcode-field coverage. Study note: the encoded bytes differ from `faddp` only in the opcode subfield, making these files useful for comparative backend study.
