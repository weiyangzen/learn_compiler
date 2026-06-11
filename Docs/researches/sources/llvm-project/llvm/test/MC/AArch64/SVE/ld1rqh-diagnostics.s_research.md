# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqh-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqh-diagnostics.s`
Purpose: negative validation for `ld1rqh`. Important checks enforce signed immediate multiples of 16 in `[-128,112]`, reject `MUL VL`, require destination `.h`, demand scalar+scalar addressing with `lsl #1`, and flag MOVPRFX incompatibility. Integration role: parser guard for the halfword-element replicate-quadword load. Risks/study notes: again, the offset step is 16 bytes while register scaling follows destination element size.
