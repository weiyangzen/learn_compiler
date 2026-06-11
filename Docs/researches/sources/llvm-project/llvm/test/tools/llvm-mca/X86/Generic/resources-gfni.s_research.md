# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-gfni.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-gfni.s`
Purpose: SSE-width GFNI test for `gf2p8affineinvqb`, `gf2p8affineqb`, and `gf2p8mulb`. Important costs mirror the AVX file’s XMM subset: affine ops are `1 uOp / 5 cyc / 1.00 RT`, multiplication is `1 uOp / 1 cyc / 0.50 RT`, and memory adds one load uOp plus 6-cycle latency increase. Integration role: baseline non-AVX GFNI coverage and a reference point for comparing `gfni.s` vs `avxgfni.s`. Risk: only XMM forms are present, so width-specific changes would surface only in the AVX companion.
