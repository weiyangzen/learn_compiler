# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avxgfni.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avxgfni.s`
Purpose: Znver4 test for AVX GFNI instructions `vgf2p8affineinvqb`, `vgf2p8affineqb`, and `vgf2p8mulb` in `xmm`/`ymm` forms. It covers register and memory operands, with immediates where required. Important outputs: affine ops are 1 uOp, latency 3, throughput 0.50 for registers and latency 10 for memory; `vgf2p8mulb` is cheaper at latency 1 and throughput 0.25 for registers, 8/0.50 for memory. Integration role: validates AVX-encoded GFNI scheduling on AMD’s vector pipelines. Study note: width does not change the model here, so the distinction is instruction class, not lane width.
