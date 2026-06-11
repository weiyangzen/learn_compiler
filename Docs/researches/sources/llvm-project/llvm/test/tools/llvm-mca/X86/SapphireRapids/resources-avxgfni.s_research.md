# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avxgfni.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avxgfni.s`
AVX GFNI coverage for VEX/AVX XMM/YMM `vgf2p8affineinvqb`, `vgf2p8affineqb`, and `vgf2p8mulb` with register and memory forms. The checks show identical 1-uOp/0.50-throughput execution on `SPRPort00/01`, with memory forms adding the standard load-port split. Integration role is ensuring AVX encodings inherit the same Sapphire Rapids GFNI scheduling as their SSE counterparts.
