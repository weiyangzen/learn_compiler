# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-f16c.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-f16c.s`
- Purpose: covers Broadwell F16C conversions: `vcvtph2ps` and `vcvtps2ph`, including XMM/YMM and register/load/store forms.
- Important symbols/configuration: checks show register forms as 2-uOp operations; memory-source forms add load cost; store-destination `vcvtps2ph` forms add store-port pressure.
- Dependencies/integration: depends on AVX/F16C instruction modeling inside Broadwell tables and on `llvm-mca` printing canonical AVX syntax with immediates.
- Risks: width-sensitive latency differences (`xmm` vs `ymm`) and store forms are easy places for regressions; immediate `$0` is part of the checked syntax.
- Study notes: good reference for how `llvm-mca` represents vector conversion instructions that are neither purely scalar nor full-width arithmetic.
