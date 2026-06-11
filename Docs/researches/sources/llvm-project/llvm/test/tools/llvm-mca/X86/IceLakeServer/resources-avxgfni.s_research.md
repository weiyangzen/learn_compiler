# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avxgfni.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avxgfni.s`
Purpose: tests AVX GFNI vector forms on Ice Lake Server. Important coverage: `vgf2p8affineinvqb`, `vgf2p8affineqb`, and `vgf2p8mulb` for XMM/YMM reg and memory operands; affine ops are 1 uOp with 5-cycle reg latency, `mulb` is 1-cycle, and memory variants add one load uOp with XMM/11 or YMM/12-cycle latencies. Dependencies/integration: exercises the VEX/AVX GFNI encodings and confirms they map onto dual integer/vector execution resources plus load ports. Risks/study notes: the file shows width-sensitive memory latency only for YMM, while affine vs multiply classes differ sharply in latency; that contrast is the main regression signal.
