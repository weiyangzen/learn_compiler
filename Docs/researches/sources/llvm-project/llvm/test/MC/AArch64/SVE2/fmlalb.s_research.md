# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalb.s`
Purpose: positive encoding tests for `fmlalb` in vector-vector and vector-lane forms, plus legal unpredicated `movprfx` cases. The file verifies SVE2/SME acceptance and `<unknown>` under `-sve2`. Integration role is opcode/reg-class coverage for lower-half FP multiply-accumulate long behavior. Study note: the examples exercise both full-vector and indexed-lane encodings, including the top legal lane index `7`.
