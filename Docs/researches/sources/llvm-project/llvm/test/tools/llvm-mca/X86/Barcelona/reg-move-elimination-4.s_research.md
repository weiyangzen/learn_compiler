# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/reg-move-elimination-4.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/reg-move-elimination-4.s`
32-bit GPR move chain after `xorl %eax,%eax`, used to confirm integer rename propagation across repeated `movl` register copies. Study note: compare with the 64-bit variant to see that the test intent is alias/rename behavior, not operand-size throughput differences.
