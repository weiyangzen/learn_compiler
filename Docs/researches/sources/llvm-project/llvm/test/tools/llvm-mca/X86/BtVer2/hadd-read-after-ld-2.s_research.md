# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/hadd-read-after-ld-2.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/hadd-read-after-ld-2.s`
Same pattern as the prior file, but with YMM `vhaddps (%rdi), %ymm1, %ymm2`. The visible differences are 2 uOps and 2.00 reciprocal throughput, so it guards width-sensitive modeling of folded loads and vector pipe usage.
