# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/incd.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incd.s`
Purpose: positive encode/decode coverage for vector and scalar `incd`, pattern aliases, and legal unpredicated MOVPRFX with vector forms. Important symbols: separate sections for vector aliases, scalar aliases, pattern encodings, and MOVPRFX compatibility. Integration role: strong regression coverage for operand overloading between scalar and vector forms. Risks/study notes: alias normalization hides some explicit operands (`all`, `mul #1`) in the printed form.
