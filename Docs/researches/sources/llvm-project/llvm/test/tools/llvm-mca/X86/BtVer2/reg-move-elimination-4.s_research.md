# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-4.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-4.s`
Integer 32-bit move-elimination chain starting from `xorl %eax, %eax`. The important stats are all in `JIntegerPRF`: 12 optimizable moves, all eliminated, with no resource pressure, making this the scalar integer analogue of the FP move-elimination tests.
