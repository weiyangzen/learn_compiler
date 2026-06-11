# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-gfni.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-gfni.s`
SSE/XMM GFNI coverage for `gf2p8affineinvqb`, `gf2p8affineqb`, and `gf2p8mulb` with register and memory sources. It confirms the same Sapphire Rapids pattern later reused by the AVX file: 1-uOp register execution on `SPRPort00/01`, 2-uOp memory forms with standard load-port contribution. Integration role is protecting the non-VEX encodings specifically.
