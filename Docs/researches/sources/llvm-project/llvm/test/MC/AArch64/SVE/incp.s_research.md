# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/incp.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incp.s`
Purpose: positive encode/decode coverage for scalar and vector `incp` across predicate element sizes. Important symbols: `x0`/`xzr` scalar results, `z31.h/.s/.d` vector results, element-type inference when omitted, and legal unpredicated MOVPRFX. Integration role: guards parser/printer behavior for the predicate-popcount increment instruction. Risks/study notes: omitted predicate suffix printing is normalized to an explicit element suffix in output.
