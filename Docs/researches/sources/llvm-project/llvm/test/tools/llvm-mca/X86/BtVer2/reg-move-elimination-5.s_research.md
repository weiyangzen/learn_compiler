# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-5.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-5.s`
64-bit version of the previous scalar move-elimination test using `xorq` and `movq`. It guards that zero-idiom plus move-elimination behavior is preserved for full-width GPR moves, not just 32-bit zero-extending ones.
