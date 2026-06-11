# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vp2intersect.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vp2intersect.s`
Purpose: verifies generic scheduling for full-width AVX-512 `vp2intersectd`/`vp2intersectq`, including register, memory, and broadcast-source forms to `%k0`. The expected model is lightweight compute (`1 uOp / 1 cyc / 0.50 RT`) with memory forms becoming `2 uOps / 8 cyc`, using SBPort1 and SBPort5 for compute and SBPort23 for loads. Integration role: anchors llvm-mca’s treatment of mask-producing intersection instructions, which are unusual because the destination is a mask register rather than a vector register. Risk: broadcast and plain memory are expected to be identical here, so future modeling that distinguishes them would require coordinated check updates.
