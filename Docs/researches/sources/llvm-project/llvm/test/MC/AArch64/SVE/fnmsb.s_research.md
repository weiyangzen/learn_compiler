# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmsb.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmsb.s`
Purpose: positive coverage for `fnmsb` encoding, printing, feature gating, and MOVPRFX compatibility. Important symbols: `.h/.s/.d` predicated forms. Integration role: validates the final fused FP negative-opcode sibling in this subset. Risks/study notes: byte differences versus `fnmad/fnmla/fnmls` are small, so this file is sensitive to encoding-bit regressions.
