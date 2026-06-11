# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-mmx.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-mmx.s`
Broad MMX-era scheduler test covering state reset (`emms`), moves, packs, arithmetic, compares, shifts, unpacks, and logical ops, with many memory-source variants. Important symbols are the explicit side effects on `emms` and `movd %mm0,(%rax)`, the mix of low-throughput legacy packed ops, and the heavy use of `SPRPort05` for many MMX computations. Risk/study note: MMX is legacy and irregular, so this file is a high-value guard against regressions in less-traveled scheduling tables.
