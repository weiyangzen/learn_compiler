# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vp2intersect.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vp2intersect.s`
This test validates `vp2intersectd/q` resource modeling, but notably runs with `-mcpu=tigerlake` despite living under `SapphireRapids`, so the checked resource names are `ICXPort*` rather than `SPRPort*`. Purpose is narrow: confirm zmm reg/mem/broadcast variants stay at 1 uOp or 2 uOps with load cost and port-0 execution. Risk/study note: the path/CPU mismatch is intentional in the visible text but easy to misread during refactors.
