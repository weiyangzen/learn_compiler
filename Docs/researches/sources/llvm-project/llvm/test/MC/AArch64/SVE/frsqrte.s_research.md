# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrte.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrte.s`
Purpose: positive encode/decode coverage for `frsqrte` on `.h/.s/.d`. Important symbols: exact encodings and shared SVE/SME/unknown harness. Integration role: regression guard for estimate opcode selection and printing. Risks/study notes: no MOVPRFX-positive cases by design.
