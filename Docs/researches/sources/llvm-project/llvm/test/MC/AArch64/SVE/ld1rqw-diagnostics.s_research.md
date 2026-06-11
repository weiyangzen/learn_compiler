# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqw-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqw-diagnostics.s`
Purpose: negative coverage for `ld1rqw`. Important checks enforce signed immediate multiples of 16 in `[-128,112]`, reject `MUL VL`, require destination `.s`, require scalar+scalar `lsl #2`, and forbid MOVPRFX-following use. Integration role: validates the word-element replicate-quadword load syntax. Risks/study notes: together with `ld1rqb/rqh/rqd`, this completes the replicate-quadword family’s width matrix.
