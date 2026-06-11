# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-f16c.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-f16c.s`
F16C test for `vcvtph2ps` and `vcvtps2ph`, covering XMM/YMM conversions and both register and memory destinations/sources. Important symbols are the immediate rounding mode `$0`, the asymmetry between load forms and store forms, and the split between compute on `SPRPort05` and stores on `SPRPort04/07/08/09`. Risk/study note: `vcvtps2ph` store forms are flagged only `MayStore`, so they are useful for verifying store-only instruction accounting.
