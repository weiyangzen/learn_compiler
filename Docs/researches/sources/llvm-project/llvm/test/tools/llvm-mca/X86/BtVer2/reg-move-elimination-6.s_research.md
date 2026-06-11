# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-6.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-6.s`
Mixed workload: `xor %rsi,%rsi`, four dependent `addq %rcx,%rcx`, and a final `movl %esi,%ecx`. The last move should still be eliminated, but unlike the pure move tests this file also checks realistic integer PRF allocation growth (`800` mappings, max `12`) under surrounding arithmetic.
