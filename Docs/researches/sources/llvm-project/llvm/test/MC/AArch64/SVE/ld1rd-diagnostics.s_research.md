# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rd-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rd-diagnostics.s`
Purpose: negative validation for `ld1rd` replicated doubleword loads. Important checks enforce offset multiples of 8 in `[0,504]`, destination width `.d` only, restricted predicates, and MOVPRFX incompatibility. Integration role: parser/semantic guard for the 64-bit replicated scalar load. Risks/study notes: this file highlights that immediate range scales with loaded scalar size, not destination vector length.
