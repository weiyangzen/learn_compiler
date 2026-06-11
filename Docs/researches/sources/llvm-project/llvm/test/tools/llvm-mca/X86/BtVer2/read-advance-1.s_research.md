# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/read-advance-1.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/read-advance-1.s`
`vaddps` produces `%xmm1`, then `vmulps (%rdi), %xmm1, %xmm2` uses a folded load operand. The comment and checks together show read-after-load behavior: the load side can be evaluated early enough that the multiply begins before the register input is fully available.
