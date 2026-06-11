# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1d-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1d-diagnostics.s`
Purpose: negative coverage for `ld1d`. Important checks enforce `mul vl` index range, restricted predicates, valid vector list shape, scalar+scalar addresses requiring `lsl #3`, scalar+vector addressing with exact `lsl/uxtw/sxtw #3` rules, vector-base immediate multiples of 8 in `[0,248]`, and MOVPRFX incompatibility. Integration role: parser reference for 64-bit element loads and their gather forms. Risks/study notes: shift-specific diagnostic text is a useful clue when debugging address-mode parsing.
