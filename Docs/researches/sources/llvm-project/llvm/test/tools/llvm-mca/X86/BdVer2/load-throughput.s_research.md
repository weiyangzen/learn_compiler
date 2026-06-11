# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/load-throughput.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/load-throughput.s`
Purpose: seven code regions benchmark pure loads across GPR, MMX, XMM, and YMM widths. The central dependency is the load queue: GPR regions are LQ-full at 87.2%, MMX/XMM regions stretch to 6.0 block throughput, and YMM loads become 2-uop ops with 800 total uOps over 400 instructions. Integration role is load-width scaling and queue-pressure regression coverage; risk is exact sensitivity to load-queue sizing and vector decomposition.
