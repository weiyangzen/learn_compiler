# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-gfni.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-gfni.s`
Purpose: scalar-width GFNI coverage for `gf2p8affineinvqb`, `gf2p8affineqb`, and `gf2p8mulb` in `xmm` forms. It checks register and memory-source variants and uses the standard Znver4 FP/LSU resource table. Important expectations mirror the AVX GFNI file: affine ops are 1 uOp, latency 3, throughput 0.50; `gf2p8mulb` is 1 uOp, latency 1, throughput 0.25; memory forms add latency 8 or 10 plus load-side resource pressure. Integration role: complements the AVX GFNI file by covering the non-AVX mnemonic family and ensuring both decode paths hit correct scheduler entries. Study note: comparing this with `resources-avxgfni.s` shows the same modeled execution shape despite different mnemonic/encoding surface.
