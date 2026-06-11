# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/hadd-read-after-ld-2.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/hadd-read-after-ld-2.s`
Purpose: same scenario as the previous file but with a YMM destination/source width. The key difference is the 10-uop decomposition for `vhaddps (%rdi), %ymm1, %ymm2` while total single-iteration cycles remain 20 in the check. Integration role is width-scaling coverage for folded horizontal adds; risk is that backend widening rules could change uOp counts without changing total latency.
