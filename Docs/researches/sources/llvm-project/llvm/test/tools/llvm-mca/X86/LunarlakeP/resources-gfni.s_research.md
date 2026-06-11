# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-gfni.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-gfni.s`
- Purpose: scalar/XMM GFNI scheduling coverage for `gf2p8affineinvqb`, `gf2p8affineqb`, and `gf2p8mulb`.
- Important content: register forms are 1 uOp, latency 3, throughput 2.00; memory forms become 2 uOps, latency 10, throughput 2.00, and add load pressure on ports 20/21/22 while keeping execution on vector ports 15/16.
- Integration/risk/study: this complements `resources-avxgfni.s` by checking the non-AVX encodings separately. The important comparison is that non-AVX GFNI register forms are slightly lower-latency than the AVX forms in this model.
