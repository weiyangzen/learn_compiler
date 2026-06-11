# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avxgfni.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avxgfni.s`
Purpose: checks VEX/AVX GFNI instructions `vgf2p8affineinvqb`, `vgf2p8affineqb`, and `vgf2p8mulb` across XMM/YMM and register/memory forms. Important symbols show two cost families: affine transforms are `1 uOp / 5 cyc / 1.00 RT` (memory adds one load uOp and 11/12-cycle latency), while `vgf2p8mulb` is cheaper at `1 uOp / 1 cyc / 0.50 RT` (7/8 cycles with memory). Integration role: provides the AVX-encoded counterpart to the scalar/SSE GFNI test and verifies width handling. Risk: only one immediate value is used, so immediate-dependent functional behavior is intentionally out of scope.
